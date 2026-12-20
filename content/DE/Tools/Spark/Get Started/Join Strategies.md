### 1. Tổng quan

Khi join hai DataFrame, Spark phải đưa các bản ghi có cùng key về **cùng một executor**. Có hai cách làm việc này:

- **Broadcast**: gửi nguyên bảng nhỏ đến mọi executor.
- **Shuffle**: phân phối lại cả hai bảng theo key qua network.

Spark có **5 chiến lược join**:

|#|Chiến lược|Shuffle?|Điều kiện join|Dùng khi|
|---|---|---|---|---|
|1|Broadcast Hash Join (BHJ)|Không|Equi-join (`=`)|Có một bảng nhỏ|
|2|Shuffle Hash Join (SHJ)|Có|Equi-join|Một bảng vừa, một bảng lớn|
|3|Sort Merge Join (SMJ)|Có, kèm sort|Equi-join, key sort được|Hai bảng đều lớn (**mặc định**)|
|4|Cartesian Product Join|Có|Không có key, chỉ inner join|Cross join|
|5|Broadcast Nested Loop Join (BNLJ)|Không|Bất kỳ, kể cả non-equi|Phương án cuối cùng|

---

### 2. Broadcast Hash Join (BHJ)

**Cơ chế:**

1. Driver thu thập bảng nhỏ rồi broadcast đến tất cả executor.
2. Mỗi executor dựng một hash table từ bảng nhỏ.
3. Từng partition của bảng lớn tra cứu (probe) vào hash table đó.

**Đặc điểm:**

- ✅ Nhanh nhất vì không shuffle bảng lớn.
- Ngưỡng tự động: `spark.sql.autoBroadcastJoinThreshold` mặc định **10MB**. Đặt `-1` để tắt.
- Giới hạn cứng: bảng broadcast tối đa khoảng **8GB**.
- ❌ Không hỗ trợ **FULL OUTER JOIN**.
- Ràng buộc phía được broadcast:
    - LEFT OUTER / LEFT SEMI / LEFT ANTI thì chỉ broadcast được bảng **phải**.
    - RIGHT OUTER thì chỉ broadcast được bảng **trái**.
- ⚠️ Rủi ro: bảng broadcast quá lớn sẽ gây OOM ở driver hoặc executor, hoặc lỗi timeout (`spark.sql.broadcastTimeout`, mặc định 300s).

```python
from pyspark.sql.functions import broadcast
df_large.join(broadcast(df_small), "id")
```

```sql
SELECT /*+ BROADCAST(s) */ * FROM large l JOIN small s ON l.id = s.id
```

---

### 3. Shuffle Hash Join (SHJ)

**Cơ chế:**

1. Shuffle cả hai bảng theo join key để cùng key nằm cùng partition.
2. Trong mỗi partition, dựng hash table từ phía nhỏ hơn.
3. Phía còn lại probe vào hash table.

**Đặc điểm:**

- Không cần sort nên nhanh hơn SMJ khi một bên đủ nhỏ để hash table **vừa bộ nhớ** của từng partition.
- Mặc định Spark ưu tiên SMJ (`spark.sql.join.preferSortMergeJoin = true`). Muốn dùng SHJ thì dùng hint hoặc đặt config này thành `false`.
- Khi tự động chọn, Spark yêu cầu phía build:
    - đủ nhỏ để dựng hash map cục bộ (nhỏ hơn threshold × số shuffle partitions);
    - nhỏ hơn phía kia ít nhất khoảng **3 lần**.
- ⚠️ Rủi ro: nếu dữ liệu bị skew thì một partition có thể quá lớn và gây OOM.
- Từ Spark 3.1, SHJ hỗ trợ cả FULL OUTER JOIN.

```sql
SELECT /*+ SHUFFLE_HASH(s) */ * FROM a JOIN s ON a.id = s.id
```

---

### 4. Sort Merge Join (SMJ) Mặc định

**Cơ chế:**

1. **Shuffle**: phân phối lại cả hai bảng theo join key.
2. **Sort**: sắp xếp mỗi partition theo key.
3. **Merge**: duyệt song song hai phía đã sort, giống bước merge trong merge sort.

**Đặc điểm:**

- ✅ Ổn định, scale tốt với hai bảng lớn. Có thể **spill xuống disk** nên ít bị OOM.
- ✅ Hỗ trợ mọi kiểu equi-join.
- ❌ Tốn chi phí cho cả shuffle lẫn sort.
- Yêu cầu join key phải **sort được**.
- Nếu hai bảng đã được **bucketed** theo cùng key và cùng số bucket, Spark bỏ qua được bước shuffle (và cả sort, nếu đã sort sẵn).

```sql
SELECT /*+ MERGE(a, b) */ * FROM a JOIN b ON a.id = b.id
-- tên khác của hint: SHUFFLE_MERGE, MERGEJOIN
```

---

### 5. Cartesian Product Join (Shuffle-and-Replicate Nested Loop Join)

**Cơ chế:** mỗi bản ghi bên trái được ghép với mọi bản ghi bên phải.

**Đặc điểm:**

- Dùng khi **không có join key** (cross join), và chỉ áp dụng cho **inner join**.
- Số dòng kết quả bằng N × M, nên rất tốn kém.
- Config `spark.sql.crossJoin.enabled` mặc định là `true` từ Spark 3.0.

```sql
SELECT /*+ SHUFFLE_REPLICATE_NL(b) */ * FROM a JOIN b
```

---

### 6. Broadcast Nested Loop Join (BNLJ)

**Cơ chế:** broadcast một bảng, sau đó với mỗi bản ghi của bảng kia thì duyệt qua toàn bộ bảng broadcast.

**Đặc điểm:**

- Hỗ trợ **mọi loại join và mọi điều kiện**, kể cả non-equi như `>`, `<`, `BETWEEN`, `LIKE`.
- ❌ **Chậm nhất**. Spark chỉ dùng khi không còn chiến lược nào khác phù hợp.
- Thường gặp với các truy vấn kiểu `a.ts BETWEEN b.start AND b.end`.

---

### 7. Thứ tự Spark chọn chiến lược

**Với equi-join (có điều kiện `=`):**

```
1. Hint của user (ưu tiên): BROADCAST > MERGE > SHUFFLE_HASH > SHUFFLE_REPLICATE_NL
2. Không có hint:
   ├─ Một bảng < autoBroadcastJoinThreshold   → BHJ
   ├─ preferSortMergeJoin=false + đủ điều kiện → SHJ
   ├─ Join key sort được                       → SMJ
   ├─ Inner join                               → Cartesian
   └─ Còn lại                                  → BNLJ
```

**Với non-equi join:**

```
├─ Có bảng broadcast được → BNLJ
├─ Inner join             → Cartesian
└─ Còn lại                → BNLJ (dù có thể bị OOM)
```

> 💡 Hint chỉ là **gợi ý**. Nếu chiến lược trong hint không hỗ trợ kiểu join đang dùng (ví dụ BROADCAST với FULL OUTER JOIN), Spark sẽ bỏ qua hint.

---

### 8. Adaptive Query Execution (AQE), từ Spark 3.0

AQE (`spark.sql.adaptive.enabled`, mặc định bật từ 3.2) **tối ưu lại plan lúc runtime** dựa trên thống kê thật sau mỗi bước shuffle:

1. **Chuyển SMJ thành BHJ**: nếu sau khi filter, một bên thực tế nhỏ hơn `spark.sql.adaptive.autoBroadcastJoinThreshold`, Spark đổi sang broadcast.
2. **Chuyển SMJ thành SHJ**: khi mọi partition đều nhỏ hơn `spark.sql.adaptive.maxShuffledHashJoinLocalMapThreshold` (Spark 3.2+).
3. **Xử lý Skew Join** (`spark.sql.adaptive.skewJoin.enabled`): tự tách các partition bị lệch thành nhiều phần nhỏ. Một partition bị coi là skew khi:
    - lớn hơn `skewedPartitionFactor` (mặc định 5) × median, **và**
    - lớn hơn `skewedPartitionThresholdInBytes` (mặc định 256MB).
4. **Coalesce partitions**: gộp các partition nhỏ sau shuffle.

---

### 9. Mẹo thực tế

- **Kiểm tra plan**: dùng `df.explain()` hoặc `df.explain("formatted")` và tìm `BroadcastHashJoin`, `SortMergeJoin`, `ShuffledHashJoin`, `BroadcastNestedLoopJoin`, `CartesianProduct`.
- **Cập nhật thống kê** để Spark ước lượng kích thước đúng: `ANALYZE TABLE t COMPUTE STATISTICS`.
- **Filter và select cột sớm**, trước khi join, để bảng nhỏ đi và dễ được broadcast.
- **Xử lý skew thủ công** nếu chưa dùng AQE: **salting**, tức thêm hậu tố ngẫu nhiên vào key bị lệch.
- **Bucketing** các bảng thường xuyên join theo cùng key để tránh shuffle lặp lại.
- **Tránh non-equi join** trên bảng lớn nếu có thể, ví dụ chuyển join theo khoảng thời gian thành equi-join theo "bucket thời gian" rồi mới filter.
- **Tăng ngưỡng broadcast cẩn thận**, chẳng hạn `spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 100*1024*1024)`, và luôn để ý bộ nhớ của driver.

---

### 10. Tóm tắt nhanh

- **Bảng nhỏ + bảng lớn** → BHJ (nhanh nhất)
- **Bảng vừa + bảng lớn** → SHJ
- **Hai bảng lớn** → SMJ (mặc định, ổn định)
- **Không có key** → Cartesian
- **Điều kiện non-equi** → BNLJ (chậm nhất)
- **Bật AQE** để Spark tự chọn lại chiến lược và tự xử lý skew lúc runtime.