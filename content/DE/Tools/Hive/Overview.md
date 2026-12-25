**Phần 1: Nền tảng**

|File|Học gì|Trả lời được câu hỏi|
|---|---|---|
|`01_Hive_Overview.md`|Hive là gì, OLAP và OLTP, schema-on-read|Khi nào dùng Hive, khi nào không?|
|`02_HDFS_YARN_Basics.md`|Block, NameNode, rename, container|Vì sao nhiều file nhỏ lại hại?|
|`03_Architecture.md`|HiveServer2, Metastore, Driver, Tez|Một câu SQL đi qua những đâu?|
|`04_Data_Types_DDL.md`|Kiểu dữ liệu, `ARRAY`/`MAP`/`STRUCT`, tạo bảng|Khai báo bảng thế nào?|
|`05_Managed_vs_External.md`|Hai loại bảng, `DROP` làm gì|`DROP TABLE` có mất dữ liệu không?|

**Phần 2: Ghi và truy vấn**

|File|Học gì|Trả lời được câu hỏi|
|---|---|---|
|`06_Loading_Data.md`|`LOAD`, `INSERT`, CTAS, thư mục tạm|Dữ liệu vào bảng bằng cách nào?|
|`07_Query_Functions.md`|`GROUP BY`, window function, `LATERAL VIEW`, UDF|Biến đổi dữ liệu ra sao?|

**Phần 3: Tổ chức lưu trữ**

|File|Học gì|Trả lời được câu hỏi|
|---|---|---|
|`08_Partitioning.md`|Static, dynamic, partition pruning|Làm sao để không quét cả bảng?|
|`09_Bucketing.md`|Chia bucket, sampling|Khác partition ở đâu?|
|`10_File_Formats.md`|ORC, Parquet, Avro, nén|Vì sao ORC đọc nhanh?|
|`11_ACID.md`|Base/delta, Compactor, lock|Sửa, xóa từng dòng thế nào?|

**Phần 4: Tối ưu và vận hành**

|File|Học gì|Trả lời được câu hỏi|
|---|---|---|
|`12_Execution_Explain.md`|Tez, DAG, shuffle, đọc `EXPLAIN`|Query chậm ở bước nào?|
|`13_Join_Optimization.md`|Map join, bucket join, data skew|Vì sao job kẹt ở 99%?|
|`14_Performance_Tuning.md`|Thống kê, CBO, vectorization, small files|Tăng tốc query thế nào?|
|`15_Security_Operations.md`|Ranger, Kerberos, đọc log|Ai được xem gì, lỗi tìm ở đâu?|
|`16_Hive_Ecosystem.md`|Spark, Iceberg, Trino|Hive đứng ở đâu hiện nay?|