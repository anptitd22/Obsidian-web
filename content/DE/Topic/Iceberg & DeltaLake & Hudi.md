**Kết luận nhanh**

- **Iceberg**: lựa chọn mặc định nếu bạn dùng nhiều engine (Snowflake, Trino, Flink, Spark, BigQuery...) hoặc muốn tránh phụ thuộc nhà cung cấp.
- **Delta Lake**: hợp nhất khi bạn dùng Databricks, Microsoft Fabric hoặc chủ yếu là Spark.
- **Hudi**: mạnh nhất cho upsert/CDC dày đặc theo khóa và ingest gần real-time, đổi lại vận hành phức tạp hơn.

Phần không có trích dẫn bên dưới là kiến thức nền của mình, chưa tra lại lần này.

### 1. Hiện trạng (cuối 2026)

| |Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Bản mới nhất mình tìm thấy|1.12.0 (30/9/2026)|4.4.0|1.2.1, table version 9|
|Quản trị|Apache|Linux Foundation, Databricks đóng góp chính|Apache, Onehouse đóng góp nhiều|
|Nguồn gốc|Netflix|Databricks|Uber|
|Hướng đi chính|v3 đang phổ biến, v4 đang thiết kế|Chuyển quyền điều phối từ filesystem sang catalog|AI/đa phương thức, ingest, index|

### 2. Kiến trúc metadata

| |Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Cấu trúc|Cây: metadata.json → manifest list → manifest → data file|Log tuần tự `_delta_log` (JSON) + checkpoint Parquet|Timeline `.hoodie` + metadata table + file group|
|Commit|Catalog đổi con trỏ nguyên tử|Ghi phiên bản log kế tiếp, hoặc qua catalog|Ghi instant lên timeline|
|Catalog|Bắt buộc, REST catalog là chuẩn chung|Không bắt buộc, nhưng đang chuyển dần sang catalog|Không bắt buộc, thường sync sang Hive/Glue|
|Điểm yếu|Commit nhỏ, liên tục làm phình metadata|Log dài thì phụ thuộc checkpoint|Nhiều thành phần và cấu hình|

Với Delta, từ bản 4.1.0, bảng do catalog quản lý đã dùng được cho production. [delta](https://delta.io/blog/2026-03-01-delta-lake-4-1-0-released)

### 3. Update, delete và upsert

| |Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Copy-on-Write|Có|Có|Có|
|Merge-on-Read|Delete file (v2), deletion vector (v3)|Deletion vector|Log file gắn với từng file group|
|Khóa bản ghi|Không bắt buộc|Không có|Khái niệm cốt lõi|
|Index để tìm bản ghi|Không, dựa vào thống kê|Không, dựa vào thống kê|Bloom, bucket, record-level, secondary|

Đây là khác biệt lớn nhất. Khi `MERGE`, Iceberg và Delta thường phải join với bảng đích để tìm file cần sửa. Hudi tra index để đến thẳng file group, nên có lợi khi update rải rác trên bảng rất lớn.

Lưu ý với Iceberg: Flink upsert thường sinh equality delete, làm chậm đọc nếu không compaction đều. Bản 1.12 cho Flink đổi loại delete này sang deletion vector. [dremio](https://www.dremio.com/blog/apache-iceberg-1-12-0-whats-new-breaking-changes-and-upgrade-guide)

### 4. Ghi đồng thời

- **Iceberg**: optimistic concurrency ở mức snapshot, xung đột thì retry.
- **Delta**: cũng optimistic. Hai lệnh INSERT không đụng nhau, còn UPDATE/DELETE/MERGE có thể xung đột với nhau và với compaction. [docs.delta.io](https://docs.delta.io/concurrency-control/)
- **Hudi**: có optimistic ở mức file, cộng thêm chế độ non-blocking (NBCC) cho nhiều writer cùng ghi một file group, để reader và compactor tự giải quyết xung đột. [hudi.apache.org](https://hudi.apache.org/docs/concurrency_control)

NBCC có giới hạn: chỉ dùng cho bảng MOR với bucket index, và chưa chạy cùng clustering. Nó cũng vẫn cần lock khi ghi metadata commit. [hudi.apache.org](https://hudi.apache.org/docs/concurrency_control)

### 5. Phân vùng và bố cục dữ liệu

| |Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Phân vùng|Hidden partitioning, người query không cần biết cột partition|Theo cột, có generated column|Theo cột|
|Đổi cách phân vùng|Chỉ đổi metadata, không ghi lại dữ liệu cũ|Cần ghi lại, hoặc dùng liquid clustering|Hạn chế|
|Clustering|Sort, Z-order, Hilbert (từ 1.12)|Liquid clustering, Z-order|Sort, Z-order, Hilbert|

Iceberg linh hoạt nhất về partition. Liquid clustering của Delta giải quyết cùng vấn đề theo hướng bỏ hẳn partition cố định.

### 6. Tính năng khác

| |Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Schema evolution|Rất tốt, theo ID cột|Tốt, đổi tên/xóa cột cần column mapping|Tốt|
|Time travel|Có|Có|Có|
|Branch/tag|Có sẵn|Không, dùng clone|Không, dùng savepoint|
|Đọc thay đổi (CDC)|Row lineage (v3), changelog|Change Data Feed|Incremental query, CDC|
|VARIANT|Có (v3)|Có (4.x)|Có, chưa hỗ trợ shredding|
|Vector/BLOB|Chưa có kiểu riêng|Chưa có kiểu riêng|Có VECTOR và BLOB từ 1.2|
|Bảo trì|Tự lên lịch hoặc dùng dịch vụ quản lý|`OPTIMIZE`, `VACUUM`; Databricks tự động hóa|Tích hợp sẵn trong pipeline ghi|

### 7. Hệ sinh thái

- **Iceberg** rộng nhất. Riêng năm 2026, Snowflake đưa v3 lên GA vào tháng 5, Redshift đọc và ghi được v3 từ cuối tháng 8, và Databricks cũng GA bảng Iceberg do Unity Catalog quản lý. [docs.snowflake.com +2](https://docs.snowflake.com/en/release-notes/2026/other/2026-05-07-iceberg-v3-ga)
- **Delta** tốt nhất trên Spark/Databricks. Ngoài ra, UniForm sinh metadata Iceberg để engine Iceberg đọc bảng Delta mà không cần copy. Phần tương thích v3 của UniForm vẫn gắn nhãn thử nghiệm ở bản 4.3. [delta](https://delta.io/blog/2026-06-22-delta-4-3-release)
- **Hudi** mạnh trên Spark và Flink, yếu hơn ở engine truy vấn. Ví dụ, Athena không ghi được Hudi và chưa hỗ trợ incremental query. [docs.amazonaws.cn](https://docs.amazonaws.cn/en_us/athena/latest/ug/querying-hudi-in-athena-considerations-and-limitations.html)

Iceberg v3 cũng chưa đồng đều: engine mở được bảng v3 không có nghĩa là hỗ trợ đủ mọi tính năng v3. Còn v4 thì chưa nên bật cho production. [dremio](https://www.dremio.com/blog/apache-iceberg-1-12-0-whats-new-breaking-changes-and-upgrade-guide)

### 8. Hiệu năng

Không có bên thắng tuyệt đối, và phần lớn benchmark đến từ bên có lợi ích liên quan. Chính Hudi cũng thừa nhận chưa benchmark nào phân định được, vì kết quả phụ thuộc chủ yếu vào dạng workload. [hudi.apache.org](https://hudi.apache.org/blog/2026/08/13/hudi-vs-iceberg-performance-benchmarks)

Một lỗi so sánh hay gặp là để cấu hình mặc định: Delta và Iceberg tối ưu sẵn cho append, còn Hudi cho dữ liệu hay thay đổi. Xu hướng thường thấy: [medium](https://medium.com/@kywe665/delta-hudi-iceberg-a-benchmark-compilation-a5630c69cffc)

- **Quét/phân tích, ít update**: ba bên gần nhau. Engine, kích thước file và compaction quan trọng hơn format.
- **Upsert rải rác, liên tục**: Hudi thường có lợi thế nhờ index.

### 9. Chọn cái nào?

|Tình huống|Nên chọn|
|---|---|
|Nhiều engine, nhiều cloud, muốn trung lập|Iceberg|
|Snowflake, Trino hoặc BigQuery là trung tâm|Iceberg|
|Databricks hoặc Microsoft Fabric|Delta, bật UniForm nếu cần engine khác đọc|
|CDC từ database, upsert liên tục, độ trễ vài phút|Hudi, hoặc thử Iceberg v3 nếu cần nhiều engine đọc|
|Bảng rất lớn, cách phân vùng hay thay đổi|Iceberg|
|Đội nhỏ, ít người vận hành|Iceberg hoặc Delta kèm dịch vụ quản lý|
