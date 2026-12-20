### 1. Note

> **Catalyst là bộ tối ưu truy vấn của Spark SQL.** Nó nhận code SQL hoặc DataFrame của bạn rồi **tự viết lại thành một kế hoạch chạy nhanh hơn**, mà kết quả vẫn giữ nguyên.

Bạn mô tả **"muốn gì"**, còn Catalyst quyết định **"làm thế nào"**. Vì vậy Spark SQL là kiểu xử lý **khai báo** (declarative).

---

### 2. Ý tưởng cốt lõi: cây (tree) và luật (rule)

Catalyst chỉ dựa trên hai khái niệm:

#### Tree: mọi truy vấn đều là một cây

```sql
SELECT name FROM users WHERE age > 18 + 2
```

```
Project [name]
└── Filter (age > (18 + 2))
    └── Relation users [id, name, age, city]
```

- Mỗi node là một phép toán: `Project` (chọn cột), `Filter`, `Join`, `Aggregate`...
- Biểu thức bên trong cũng là cây: `age > (18 + 2)` gồm `GreaterThan(age, Add(18, 2))`.

#### Rule: luật biến cây này thành cây khác

Mỗi rule là một hàm **"tìm mẫu, rồi thay thế"** (pattern matching trong Scala):

```scala
// Constant folding: thấy phép cộng 2 hằng số thì tính sẵn
case Add(Literal(a), Literal(b)) => Literal(a + b)
```

Kết quả: `age > (18 + 2)` thành `age > 20`.

#### Batch và Fixed point

- Các rule được gom thành **batch** (nhóm).
- Mỗi batch chạy **lặp đi lặp lại cho tới khi cây không đổi nữa** (fixed point), vì rule này áp xong có thể mở đường cho rule khác.

---

### 3. Bốn giai đoạn của Catalyst

```
  SQL / DataFrame
        │
        ▼
┌────────────────────┐
│ ① ANALYSIS         │  Unresolved → Analyzed Logical Plan
│   (Analyzer)       │  Kiểm tra bảng, cột, kiểu dữ liệu qua Catalog
└────────────────────┘
        ▼
┌────────────────────┐
│ ② LOGICAL          │  Analyzed → Optimized Logical Plan
│   OPTIMIZATION     │  Áp các rule tối ưu (rule-based)
└────────────────────┘
        ▼
┌────────────────────┐
│ ③ PHYSICAL         │  Logical → Physical Plan
│   PLANNING         │  Chọn thuật toán cụ thể (loại join, loại aggregate)
└────────────────────┘
        ▼
┌────────────────────┐
│ ④ CODE GENERATION  │  Physical Plan → bytecode JVM
│   (Tungsten)       │  Whole-stage codegen
└────────────────────┘
        ▼
     Chạy trên cluster  (AQE có thể tối ưu lại lúc đang chạy)
```

#### ① Analysis: "câu này có hợp lệ không?"

- Sau khi parse, plan còn **unresolved**: Spark chưa biết `users` là bảng nào, `age` thuộc kiểu gì.
- **Analyzer** tra **Catalog** để:
    - Xác định bảng và cột tồn tại, gán ID riêng cho mỗi cột (ví dụ `age#12`).
    - Suy ra kiểu dữ liệu và tự thêm phép ép kiểu khi cần.
    - Báo lỗi sớm, kiểu `AnalysisException: Column 'agee' does not exist`.

> 💡 Vì sao gõ sai tên cột thì báo lỗi ngay, dù Spark là lazy? Vì **Analysis chạy ngay khi bạn tạo DataFrame**, chưa cần tới action.

#### ② Logical Optimization: "viết lại cho gọn và nhẹ"

Đây là phần chính của Catalyst, xem chi tiết ở mục 4.

#### ③ Physical Planning: "chạy bằng cách nào?"

- Một logical plan có **nhiều cách thực thi**. Ví dụ `Join` có thể chạy bằng Broadcast Hash Join, Sort-Merge Join...
- Catalyst sinh ra các phương án rồi chọn một phương án dựa trên **luật cố định và thống kê kích thước**.
- Đây cũng là lúc chèn **`Exchange`** (shuffle) vào chỗ cần chia lại dữ liệu.

#### ④ Code Generation

- Gộp các phép toán liên tiếp trong cùng một stage thành **một hàm Java duy nhất**, rồi biên dịch tại chỗ (bằng Janino).
- Nhờ vậy tránh được việc gọi hàm ảo cho từng dòng và từng phép toán, kết quả chạy nhanh gần bằng code viết tay.
- Trong `explain()`, node có dấu **`*`** (ví dụ `*(1) Filter`) là node đã được codegen.

---

### 4. Các rule tối ưu quan trọng (giai đoạn ②)

#### 4.1. Predicate Pushdown: đẩy điều kiện lọc xuống sớm nhất có thể

```python
df = orders.join(customers, "cid").filter(F.col("country") == "VN")
```

```
Trước:                          Sau:
Filter (country = VN)           Join
└── Join                        ├── orders
    ├── orders                  └── Filter (country = VN)
    └── customers                   └── customers
```

- Lọc **trước** khi join, nên join ít dòng hơn và shuffle ít dữ liệu hơn.
- Nếu nguồn là **Parquet hoặc ORC**, điều kiện được đẩy xuống tận **lúc đọc file**. Spark dùng min/max lưu trong mỗi khối dữ liệu (row group) để **bỏ qua cả khối** không thỏa điều kiện.
- Thấy trong plan ở dòng: `PushedFilters: [IsNotNull(country), EqualTo(country,VN)]`

#### 4.2. Column Pruning: chỉ đọc cột cần dùng

```python
spark.read.parquet("users").select("name").filter("age > 20")
```

→ Chỉ đọc 2 cột `name` và `age`, bỏ qua mọi cột còn lại. Với định dạng cột như Parquet, điều này **tiết kiệm I/O rất lớn**.

- Thấy trong plan ở dòng: `ReadSchema: struct<name:string,age:int>`

#### 4.3. Constant Folding: tính sẵn hằng số

`age > 18 + 2` thành `age > 20`

#### 4.4. Boolean Simplification: rút gọn logic

|Trước|Sau|
|---|---|
|`a > 5 AND true`|`a > 5`|
|`a > 5 OR true`|`true`|
|`NOT (a > 5)`|`a <= 5`|
|`WHERE 1 = 0`|Trả về rỗng luôn, **không cần đọc dữ liệu**|

#### 4.5. Combine Filters và Collapse Project: gộp các bước liền nhau

```python
df.filter("a > 1").filter("b < 5").select("a","b","c").select("a")
```

→ Thành `Filter(a > 1 AND b < 5)` cùng một `Project [a]` duy nhất.  
- Vì vậy **bạn không cần lo viết nhiều `.filter()` hay `.select()` liên tiếp**.

#### 4.6. Một số rule khác

|Rule|Ý nghĩa|
|---|---|
|**Null propagation**|`NULL + 1` thành `NULL`, `NULL > 5` thành `NULL`|
|**Limit pushdown**|Đẩy `LIMIT` xuống qua `Union` hoặc `Project`|
|**Infer filters from constraints**|Từ `a.id = b.id` và `a.id > 10`, tự suy ra thêm `b.id > 10`|
|**Eliminate sorts**|Bỏ `ORDER BY` thừa, ví dụ sort nằm trong subquery rồi lại bị aggregate|
|**Rewrite subquery**|Đổi `IN (subquery)` hoặc `EXISTS` thành semi join hoặc anti join|

---

### 5. Physical Planning: chọn chiến lược join

Đây là quyết định **ảnh hưởng hiệu năng nhiều nhất**.

|Chiến lược|Khi nào được chọn|Có shuffle không?|
|---|---|---|
|**Broadcast Hash Join**|Một bên nhỏ hơn `spark.sql.autoBroadcastJoinThreshold` (mặc định **10MB**), hoặc có hint|❌ Không shuffle bảng lớn|
|**Shuffle Hash Join**|Một bên nhỏ vừa phải, đủ để dựng bảng băm trong RAM mỗi partition|✅ Shuffle cả 2 bên, không cần sort|
|**Sort-Merge Join**|**Mặc định cho equi-join hai bảng lớn**|✅ Shuffle và sort cả 2 bên|
|**Broadcast Nested Loop Join**|Join không bằng nhau (`a.x < b.y`), một bên nhỏ|❌|
|**Cartesian Product**|Cross join hoặc không có điều kiện|💀 Rất tốn|

**Ép Spark chọn chiến lược bằng hint:**

```python
df1.join(F.broadcast(df2), "id")
df1.join(df2.hint("shuffle_hash"), "id")
```

```sql
SELECT /*+ BROADCAST(c) */ * FROM orders o JOIN customers c ON o.cid = c.id
```

---

### 6. Rule-based và Cost-based

|          | **RBO (Rule-Based)**                    | **CBO (Cost-Based)**                                                    |
| -------- | --------------------------------------- | ----------------------------------------------------------------------- |
| Cách làm | Áp luật cố định, không cần biết dữ liệu | Ước lượng **chi phí** từng phương án dựa trên thống kê                  |
| Dùng gì  | Cấu trúc của truy vấn                   | Số dòng, số giá trị khác nhau, min/max, histogram                       |
| Mặc định | Luôn bật                                | Tắt** (`spark.sql.cbo.enabled = false`)                                 |
| Giúp gì  | Pushdown, pruning, folding...           | **Sắp lại thứ tự join** khi có nhiều bảng, chọn broadcast chính xác hơn |

Bật CBO thì phải **thu thập thống kê trước**:

```sql
ANALYZE TABLE orders COMPUTE STATISTICS FOR COLUMNS cid, amount;
```

```python
spark.conf.set("spark.sql.cbo.enabled", True)
spark.conf.set("spark.sql.cbo.joinReorder.enabled", True)
```

Thống kê **cũ hoặc sai** có thể làm CBO chọn **sai**. Đây là lý do CBO ít được dùng. Thay vào đó, người ta dựa vào **AQE**, vì AQE dùng **số liệu thật lúc chạy** thay vì số ước lượng.

---

### 7. Catalyst (lúc lập plan) và AQE (lúc chạy)

| |**Catalyst (tĩnh)**|**AQE (động)**|
|---|---|---|
|Thời điểm|**Trước** khi chạy|**Giữa các stage** khi đang chạy|
|Dữ liệu dùng|Thống kê ước lượng (kích thước file, thống kê CBO)|**Kích thước thật** của dữ liệu shuffle|
|Làm được|Mọi rule ở mục 4, chọn join ban đầu|Gộp partition nhỏ, **đổi sort-merge join thành broadcast join**, tách partition skew|

Hai cái **bổ sung cho nhau**: Catalyst lập kế hoạch, AQE sửa kế hoạch khi đã thấy số liệu thật.

**Dynamic Partition Pruning (DPP)** từ Spark 3.0 (bật mặc định):

```sql
SELECT * FROM sales s JOIN dates d ON s.date_id = d.id
WHERE d.year = 2024
```

→ Spark lấy danh sách `date_id` thỏa `year = 2024` từ bảng `dates`, rồi **chỉ đọc các partition tương ứng** của bảng `sales` (bảng được partition theo `date_id`). Trong plan, bạn sẽ thấy `dynamicpruningexpression` hoặc `PartitionFilters`.

---

### 8. Những thứ Catalyst hạn chế 

Catalyst chỉ tối ưu được những gì nó **hiểu**:

| Thủ phạm                               | Vì sao                                                                                                                   |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **UDF (nhất là Python UDF)**           | Là "hộp đen": Catalyst không biết bên trong làm gì, nên **không pushdown được** điều kiện chứa UDF và không codegen được |
| **RDD**                                | Không đi qua Catalyst                                                                                                    |
| **Ép kiểu lệch**                       | Ví dụ so cột string với số, `WHERE id_str = 123`, Spark tự ép kiểu và có thể làm mất pushdown                            |
| **Filter dùng hàm trên cột partition** | `WHERE year(date) = 2024` có thể không prune được partition, còn `WHERE date >= '2024-01-01'` thì được                   |
| **Plan quá dài**                       | Lặp `withColumn` hàng trăm lần làm Analyzer rất chậm. Gom lại bằng một lần `select`                                      |

```python
# ❌ Catalyst không đẩy được điều kiện xuống Parquet
df.filter(my_udf(F.col("city")) == "HN")

# ✅ Dùng hàm có sẵn thì Catalyst hiểu và tối ưu được
df.filter(F.upper(F.col("city")) == "HN")
```

---

### 9. Đọc `explain()` để thấy Catalyst làm gì

```python
df = spark.read.parquet("orders") \
     .filter("amount > 10 + 5") \
     .groupBy("cid").agg(F.sum("amount"))

df.explain(mode="extended")   # đủ 4 loại plan
df.explain(mode="formatted")  # dễ đọc nhất
```

Output rút gọn:

```
== Parsed Logical Plan ==        ← ① vừa parse xong
'Aggregate ['cid], ['cid, sum('amount)]
+- 'Filter ('amount > (10 + 5))
   +- 'UnresolvedRelation [orders]

== Analyzed Logical Plan ==      ← ① đã resolve, có ID cột
Aggregate [cid#1], [cid#1, sum(amount#2) ...]
+- Filter (amount#2 > (10 + 5))
   +- Relation [id#0,cid#1,amount#2,note#3] parquet

== Optimized Logical Plan ==     ← ② sau tối ưu
Aggregate [cid#1], ...
+- Project [cid#1, amount#2]               ← column pruning: bỏ id, note
   +- Filter (isnotnull(amount#2) AND (amount#2 > 15))   ← constant folding
      +- Relation [...] parquet

== Physical Plan ==              ← ③ ④
*(2) HashAggregate(keys=[cid#1], functions=[sum])           ← final agg
+- Exchange hashpartitioning(cid#1, 200)                    ← SHUFFLE
   +- *(1) HashAggregate(keys=[cid#1], functions=[partial_sum])  ← map-side combine
      +- *(1) Filter (amount#2 > 15)
         +- *(1) ColumnarToRow
            +- FileScan parquet [cid#1,amount#2]
               PushedFilters: [IsNotNull(amount), GreaterThan(amount,15)]  ← pushdown
               ReadSchema: struct<cid:int,amount:int>                     ← pruning
```

**Checklist khi đọc plan:**

- ✅ `PushedFilters` có điều kiện của bạn chưa?
- ✅ `ReadSchema` chỉ có các cột cần dùng chưa?
- ✅ Có bao nhiêu `Exchange` (shuffle)?
- ✅ Join là `BroadcastHashJoin` hay `SortMergeJoin`?
- ✅ Các node có dấu `*` (codegen) không?
- ✅ Có `partial_` (gộp sơ bộ) trước `Exchange` không?

---

### 10. Mở rộng Catalyst (nâng cao)

Catalyst được thiết kế để **cắm thêm rule** của riêng bạn qua `SparkSessionExtensions` (viết bằng Scala):

- Thêm rule tối ưu logic hoặc chiến lược vật lý tùy chỉnh.
- Delta Lake, Iceberg và Apache Gluten đều dùng cơ chế này để chèn logic riêng vào plan, ví dụ data skipping hay chạy native.

---

#### 🧠 Tóm tắt 6 dòng

1. **Catalyst** = bộ tối ưu của Spark SQL, hoạt động bằng **cây và luật**, áp lặp cho tới khi cây không đổi.
2. Bốn giai đoạn: **Analysis → Logical Optimization → Physical Planning → Codegen**.
3. Các rule đáng nhớ nhất: **Predicate Pushdown** và **Column Pruning**, vì chúng giảm I/O nhiều nhất.
4. Quyết định lớn nhất ở physical planning là **chọn chiến lược join**. Broadcast được chọn khi một bên dưới 10MB.
5. **RBO** luôn bật. **CBO** tắt mặc định và cần `ANALYZE TABLE`. **AQE** sửa plan lúc chạy bằng số liệu thật.
6. **UDF làm Catalyst "mù"**, nên ưu tiên hàm có sẵn và dùng `explain()` để kiểm tra.