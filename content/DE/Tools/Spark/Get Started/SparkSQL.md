### 1. Khái niệm cốt lõi (Core Concepts)

- **Spark SQL**: Là high level so với RDD,  một module của Spark chuyên dùng cho việc xử lý dữ liệu có cấu trúc (structured data processing).

```
┌───────────────────────────────────────────────────────┐
│ SQL │ DataFrame/Dataset │ Structured Streaming │ MLlib│← cách bạn viết code
├───────────────────────────────────────────────────────┤
│            SPARK SQL ENGINE (Catalyst + Tungsten)     │← tối ưu và thực thi
├───────────────────────────────────────────────────────┤
│                  Spark Core (RDD, scheduler)          │← chạy task trên cluster
└───────────────────────────────────────────────────────┘
```

- **Điểm vượt trội so với RDD API**:
    - Cung cấp cho Spark thông tin chi tiết hơn về **cấu trúc của dữ liệu** và **phép tính toán** đang thực thi.
    - Spark sử dụng thông tin bổ sung này để thực hiện các **cơ chế tối ưu hóa nội bộ**.

- **Bộ máy thực thi thống nhất (Unified Execution Engine)**: Tất cả các API (SQL, DataFrame, Dataset) và ngôn ngữ đều dùng chung một engine tính toán bên dưới, giúp người dùng dễ dàng chuyển đổi qua lại giữa các API.

>Spark SQL không chỉ là viết câu SQL trong Spark. **`df.groupBy().agg()` cũng là Spark SQL**, vì nó đi qua đúng engine đó.

> **PySpark DataFrame nhanh ngang Scala** chính là vì code Python chỉ dùng để **mô tả plan**, còn việc thực thi do Spark SQL engine trên JVM đảm nhận.

### 2. Hai cách viết, một kết quả

```python
# Cách 1: SQL
df.createOrReplaceTempView("orders")
spark.sql("""
    SELECT customer_id, SUM(amount) AS total
    FROM orders
    WHERE amount > 10
    GROUP BY customer_id
""")

# Cách 2: DataFrame API
df.filter(F.col("amount") > 10) \
  .groupBy("customer_id") \
  .agg(F.sum("amount").alias("total"))
```

→ Hai cách sinh ra **cùng một physical plan** nên tốc độ **như nhau**. Bạn cứ chọn cách nào dễ đọc hơn.

### 3. Bên trong: một câu lệnh đi qua những bước nào?

```
SQL / DataFrame
      │
      ▼
① Unresolved Logical Plan     ← parse cú pháp, chưa biết bảng hay cột có tồn tại không
      │  (Analyzer + Catalog)
      ▼
② Analyzed Logical Plan       ← đã kiểm tra tên bảng, cột, kiểu dữ liệu
      │  (Optimizer, tức Catalyst)
      ▼
③ Optimized Logical Plan      ← áp các luật tối ưu
      │  (Planner)
      ▼
④ Physical Plan               ← chọn thuật toán cụ thể, chèn Exchange (shuffle)
      │  (Tungsten: Whole-stage Codegen)
      ▼
⑤ Code JVM được sinh ra → chạy thành các task trên executor
      │
      ▼  (AQE có thể tối ưu lại giữa các stage lúc đang chạy)
```

Xem các bước này bằng: `df.explain(mode="extended")`

#### Catalyst Optimizer: "bộ não" tối ưu

Một vài luật nó tự áp dụng:

| Luật                                      | Ý nghĩa                                                                                                    |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Predicate pushdown**                    | Đẩy `WHERE` xuống sát nguồn dữ liệu. Với Parquet, Spark có thể bỏ qua cả khối dữ liệu không thỏa điều kiện |
| **Column pruning**                        | Chỉ đọc những cột thật sự được dùng                                                                        |
| **Constant folding**                      | Tính sẵn biểu thức hằng, ví dụ `1 + 2` thành `3`                                                           |
| **Join reordering, chọn chiến lược join** | Broadcast join, sort-merge join hay shuffle hash join                                                      |

#### Tungsten: "cơ bắp" thực thi

- **Whole-stage codegen:** gộp nhiều phép toán liên tiếp thành **một hàm JVM duy nhất**, tránh gọi hàm cho từng dòng. Trong `explain()`, đó là các dòng có dấu `*`.
- **Định dạng nhị phân gọn** (UnsafeRow), quản lý bộ nhớ hiệu quả hơn và giảm áp lực GC.

### 4. Spark SQL còn cung cấp gì?

- **Data Sources API:** đọc và ghi Parquet, ORC, JSON, CSV, JDBC, Delta, Iceberg...
- **Catalog:** quản lý database, bảng và view (`spark.catalog`). Có thể dùng **Hive Metastore** hoặc **Unity Catalog** để chia sẻ metadata.
- **Tương thích Hive:** đọc được bảng Hive và dùng được phần lớn cú pháp HiveQL.
- **Thrift Server (JDBC/ODBC):** cho các công cụ BI như Tableau hay DBeaver kết nối và chạy SQL trên Spark.
