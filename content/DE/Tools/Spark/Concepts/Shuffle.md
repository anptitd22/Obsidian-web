### 0. Một câu để nhớ

> **Shuffle = chia lại dữ liệu theo key qua mạng, để mọi record cùng key về chung một partition.**  
> Đây là thao tác **đắt nhất** trong Spark, và cũng là nơi **cắt job thành nhiều stage**.

---

### 1. Hình dung bằng ví dụ đời thường

Giả sử có **3 bưu cục** (executor), mỗi nơi giữ một đống thư lộn xộn gửi đi nhiều tỉnh. Mục tiêu là **gom thư theo tỉnh**.

1. **Mỗi bưu cục tự phân loại** thư của mình vào các ngăn: ngăn Hà Nội, ngăn Huế, ngăn Sài Gòn... → _Shuffle Write_
2. **Báo về tổng cục:** "Ngăn Hà Nội của tôi có 2kg thư" → _Driver / MapOutputTracker_
3. **Xe của từng tỉnh** đi một vòng qua cả 3 bưu cục để lấy đúng ngăn của tỉnh mình → _Shuffle Read_
4. Về tới tỉnh thì **gom lại và xử lý** → _Aggregate / Join_

Những chỗ tốn kém: phân loại thì mất công (CPU, sort), cất vào kho cũng mất công (ghi đĩa), xe chạy qua lại tốn xăng (network), và **tỉnh nào cũng phải chờ cả 3 bưu cục phân loại xong** mới được đi lấy (hàng rào giữa 2 stage).

---

### 2. Khi nào có shuffle?

|Narrow transformation (không shuffle)|Wide transformation (có shuffle)|
|---|---|
|`select`, `filter`, `withColumn`, `map`|`groupBy().agg()`, `join` (trừ broadcast join)|
|`union`, `coalesce` (khi giảm số partition)|`distinct`, `repartition`, `orderBy`|
|Mỗi partition đầu ra chỉ cần **1** partition đầu vào|Mỗi partition đầu ra cần dữ liệu từ **nhiều** partition đầu vào|

📌 Mỗi lần shuffle tạo ra **một ranh giới stage**:

```
[Stage 1: read → filter → partial agg] ══shuffle══▶ [Stage 2: final agg → write]
```

📌 Cách nhận biết trong `df.explain()`: tìm dòng **`Exchange`**. Mỗi `Exchange` là một lần shuffle.

---

### 3. Vòng đời của một lần shuffle

```
┌────────────────────── STAGE 1 (Map side) ──────────────────────┐
│ ① Mỗi task đọc partition của mình và chạy các phép narrow      │
│ ② Tính partition đích cho từng record: hash(key) mod N         │
│ ③ Gộp sơ bộ (map-side combine) nếu là phép aggregate           │
│ ④ Sort theo partition id, rồi ghi 1 file .data + 1 file .index │
│ ⑤ Báo Driver: "output của tôi ở đâu, mỗi phần nặng bao nhiêu"  │
└────────────────────────────────────────────────────────────────┘
                 │   ⏸ Chờ TẤT CẢ task Stage 1 xong
                 ▼
┌──────────────────────────── DRIVER ────────────────────────────┐
│ ⑥ (Nếu bật AQE) xem kích thước thật, gộp partition nhỏ,        │
│    tách partition bị skew                                      │
│ ⑦ Tạo task cho Stage 2: 1 task cho mỗi partition               │
└────────────────────────────────────────────────────────────────┘
                 ▼
┌───────────────────── STAGE 2 (Reduce side) ────────────────────┐
│ ⑧ Task hỏi Driver vị trí các block cần đọc                     │
│ ⑨ Kéo block song song: local thì đọc đĩa, remote thì qua mạng  │
│ ⑩ Deserialize, merge (và sort nếu cần), rồi tính kết quả       │
└────────────────────────────────────────────────────────────────┘
```

---

### 4. Chi tiết từng phần

#### 4.1. Số partition và số task

**Quy tắc:** `1 partition = 1 task`.

|Stage|Số partition được quyết định bởi|
|---|---|
|Stage đọc file|Kích thước dữ liệu và `spark.sql.files.maxPartitionBytes` (mặc định **128MB**), **không phải** số file|
|Stage sau shuffle|`spark.sql.shuffle.partitions` (mặc định **200**)|
|Khi bật AQE (mặc định từ Spark 3.2)|Có thể **thay đổi lúc chạy** dựa trên kích thước thật của dữ liệu shuffle|

**Thời điểm:**

- Kế hoạch về số partition có từ lúc lập **Physical Plan**.
- Task của Stage 1 được tạo ngay khi job chạy.
- Task của Stage 2 **chỉ được tạo khi Stage 1 xong**, vì phải có dữ liệu thì mới có việc để làm.

#### 4.2. Phân chia record: Hash Partitioner

```
partition_đích = pmod( murmur3_hash(key), N )
```

- Cùng key thì luôn ra **cùng partition**, ở bất kỳ task nào. Đây là đảm bảo cốt lõi của shuffle.
- Nhiều key khác nhau có thể rơi vào cùng một partition, chuyện này bình thường.
- `orderBy` thì dùng **Range Partitioner** thay vì hash: Spark lấy mẫu dữ liệu để chia theo khoảng giá trị, nhờ vậy kết quả có thứ tự giữa các partition.

#### 4.3. Map-side combine (gộp sơ bộ)

Với `groupBy("k").sum("v")`, plan thực tế là:

```
HashAggregate (partial)  →  Exchange  →  HashAggregate (final)
     [Stage 1]              [shuffle]        [Stage 2]
```

```
Task có: (A,10), (A,15), (B,5)
→ partial: (A,25), (B,5)     ← shuffle 2 dòng thay vì 3
```

👉 Đây là lý do **`groupByKey` trên RDD bị coi là "tội đồ"**: nó không gộp trước, nên toàn bộ dữ liệu thô phải đi qua mạng.

#### 4.4. Shuffle Write: file trên đĩa trông thế nào

Spark ngày nay dùng **Sort-based Shuffle** (Hash Shuffle cũ đã bị xóa từ Spark 2.0):

1. Record vào **buffer trong RAM**, được sắp theo partition id.
2. Khi RAM đầy thì **spill** ra đĩa thành các file tạm.
3. Cuối task, các file tạm được merge thành **đúng 2 file**:

```
shuffle_<shuffleId>_<mapId>.data
  ┌──────────┬──────────┬──────────┬─────┬────────────┐
  │ block P0 │ block P1 │ block P2 │ ... │ block P199 │
  └──────────┴──────────┴──────────┴─────┴────────────┘
shuffle_<shuffleId>_<mapId>.index
  [offset P0, offset P1, offset P2, ..., offset P199]
```

- **Shuffle block** là phần dữ liệu của một partition đích nằm trong file `.data`.
- Partition đích nào không có dữ liệu thì block đó có độ dài 0.
- File nằm trên **đĩa local của executor** (`spark.local.dir`), không nằm trên HDFS hay S3.

**Vì sao phải ghi đĩa?** Stage 2 chưa chạy ngay, RAM thì có hạn, và nhờ ghi đĩa nên khi Stage 2 lỗi chỉ cần đọc lại file mà **không phải chạy lại Stage 1**.

#### 4.5. Metadata và MapOutputTracker

- Mỗi map task xong sẽ gửi cho Driver một **MapStatus**: "tôi ở executor X, block P0 nặng 1.2MB, block P1 nặng 800KB..."
- Driver lưu các MapStatus trong **MapOutputTracker**, giống một "danh bạ" chỉ chỗ nằm của dữ liệu.
- Chỉ **metadata** (nhỏ) đi về Driver. **Dữ liệu thật** (lớn) vẫn nằm trên đĩa của executor.
- Kích thước từng block chính là thông tin **AQE dựa vào** để gộp partition hoặc xử lý skew.

#### 4.6. Shuffle Read: kéo dữ liệu về

Task phụ trách partition **P** làm 3 việc:

1. Hỏi MapOutputTracker: "block P nằm ở những executor nào?" Kết quả được lưu lại (cache) trên executor.
2. Kéo block:
    - **Local:** block nằm cùng executor, đọc thẳng từ đĩa.
    - **Remote:** gửi yêu cầu tới **BlockManager** của executor kia (qua Netty). Bên đó tra file `.index` để tìm offset, đọc đúng đoạn cần rồi stream về.
    - Kéo **song song** từ nhiều nơi. Lượng dữ liệu đang kéo cùng lúc bị giới hạn bởi `spark.reducer.maxSizeInFlight` (mặc định 48MB).
3. Deserialize, merge, sort (nếu cần), rồi chạy phép tính cuối.

> **BlockManager:** "thủ kho" trên mỗi executor, quản lý shuffle block, dữ liệu cache và biến broadcast.  
> **External Shuffle Service:** một tiến trình riêng trên mỗi node, chuyên phục vụ shuffle file. Nhờ nó, executor bị tắt (ví dụ do dynamic allocation) thì dữ liệu shuffle vẫn còn để đọc.

---

### 5. Ví dụ chạy tay

python

```python
spark.conf.set("spark.sql.shuffle.partitions", 2)
df.groupBy("key").sum("amount")
```

**Dữ liệu ban đầu** (giả sử A→P0, B→P1, C→P0):

|Partition đầu vào|Executor|Dữ liệu|
|---|---|---|
|0|E3|(A,10), (A,15), (B,20)|
|1|E5|(A,30), (C,40)|
|2|E7|(A,5), (B,15)|

**Stage 1: partial aggregate và shuffle write**

|Map task|Sau gộp sơ bộ|Block P0|Block P1|
|---|---|---|---|
|0 (E3)|(A,25), (B,20)|(A,25)|(B,20)|
|1 (E5)|(A,30), (C,40)|(A,30), (C,40)|_(rỗng)_|
|2 (E7)|(A,5), (B,15)|(A,5)|(B,15)|

**Stage 2: shuffle read và final aggregate**

|Reduce task|Chạy ở|Kéo về|Kết quả|
|---|---|---|---|
|P0|E3|(A,25) local · (A,30),(C,40) từ E5 · (A,5) từ E7|**A=60, C=40**|
|P1|E5|(B,20) từ E3 · rỗng (local) · (B,15) từ E7|**B=35**|

✅ Mọi giá trị của A đều về P0, mọi giá trị của B đều về P1. Đó chính là mục đích của shuffle.

---

### 6. Vì sao shuffle đắt?

|#|Chi phí|Giải thích|
|---|---|---|
|1|**Disk I/O**|Ghi đĩa ở Stage 1, đọc lại ở Stage 2, cộng thêm spill khi thiếu RAM|
|2|**Network I/O**|Phần lớn dữ liệu phải đi qua mạng. 1TB qua mạng 10Gbps mất khoảng 14 phút nếu chỉ có một đường truyền|
|3|**CPU**|Hash, sort, nén, serialize và deserialize|
|4|**Nhiều block nhỏ**|Có M × R block (M = số map task, R = số reduce partition). Ví dụ 10k × 2k = 20 triệu lượt đọc nhỏ lẻ|
|5|**Hàng rào giữa stage**|Một task chậm (straggler) ở Stage 1 sẽ làm cả Stage 2 phải chờ|
|6|**GC**|Hàng triệu object khiến JVM dừng để dọn rác, task trông như bị "treo"|
|7|**Data skew**|Một key quá lớn dồn vào một partition, cả job phải chờ đúng task đó|

---

### 7. Cách giảm hoặc tránh shuffle

|Cách|Khi nào dùng|
|---|---|
|**Broadcast join** (`broadcast(df_nho)`)|Bảng nhỏ (mặc định dưới 10MB, xem `autoBroadcastJoinThreshold`): gửi bản sao bảng nhỏ đến mọi executor, bảng lớn **không phải shuffle**|
|**Filter và select sớm**|Bớt số dòng và số cột trước khi tới `Exchange`|
|**Dùng `agg` / `reduceByKey`** thay vì `groupByKey`|Tận dụng map-side combine|
|**Bật AQE**|Tự gộp partition nhỏ, tự tách partition skew, tự đổi sang broadcast join khi phát hiện bảng nhỏ|
|**Chỉnh `shuffle.partitions`**|Nhắm mỗi partition khoảng **100–200MB**. Dữ liệu nhỏ mà để 200 partition thì sinh ra quá nhiều task vụn|
|**Bucketing**|Join hoặc groupBy lặp đi lặp lại trên cùng một key: chia bucket sẵn khi ghi bảng để bỏ shuffle về sau|
|**Salting**|Key bị skew nặng: thêm hậu tố ngẫu nhiên để chia key lớn ra nhiều partition|
|`coalesce(n)` thay vì `repartition(n)`|Khi chỉ cần **giảm** số partition (ví dụ trước khi ghi file), vì `coalesce` không shuffle|

---

### 8. Câu hỏi phỏng vấn hay gặp

**Q: Shuffle là gì và vì sao tốn kém?**  
A: Là việc chia lại dữ liệu theo key qua mạng. Nó tốn kém vì kéo theo disk I/O, network, serialize, phải chờ hàng rào giữa các stage, và dễ bị skew.

**Q: Một map task tạo bao nhiêu file shuffle?**  
A: Với sort-based shuffle là 2 file (`.data` và `.index`). Hash shuffle cũ tạo M × R file, nhưng đã bị bỏ.

**Q: Driver có giữ dữ liệu shuffle không?**  
A: Không. Driver chỉ giữ metadata trong MapOutputTracker, dữ liệu thật nằm trên đĩa của executor.

**Q: `repartition` khác `coalesce` thế nào?**  
A: `repartition` luôn shuffle, có thể tăng hoặc giảm số partition, và dữ liệu được chia đều. `coalesce` không shuffle, chỉ giảm được, và có thể bị lệch.

**Q: Vì sao `groupByKey` chậm hơn `reduceByKey`?**  
A: Vì `groupByKey` không gộp sơ bộ ở phía map, nên toàn bộ dữ liệu thô phải đi qua mạng.

**Q: Nếu executor chứa shuffle file bị chết thì sao?**  
A: Task của Stage 2 báo lỗi `FetchFailedException`, và Spark chạy lại **chỉ những map task** có output bị mất. External Shuffle Service giúp giảm rủi ro này.

**Q: Làm sao biết job có bao nhiêu lần shuffle?**  
A: Đếm số node `Exchange` trong `explain()`, hoặc xem số stage và các cột Shuffle Read/Write trong Spark UI.

---

#### 🧠 Tóm tắt 5 dòng

1. **Wide transformation** gây ra shuffle, và shuffle **cắt job thành stage**.
2. **Map side:** `hash(key) mod N`, gộp sơ bộ, rồi ghi **1 file `.data` + 1 file `.index`** trên đĩa local.
3. **Driver** chỉ giữ **metadata** (MapOutputTracker).
4. **Reduce side:** kéo block của mình từ **mọi** executor, merge rồi tính.
5. Cách tối ưu: **tránh shuffle** (broadcast, filter sớm), **làm shuffle nhẹ đi** (gộp sơ bộ, AQE, chỉnh số partition), và **xử lý skew**.