**Data Warehouse (kho dữ liệu)**

- Là nơi lưu **dữ liệu có cấu trúc** đã được làm sạch và chuẩn hóa để phục vụ báo cáo và BI.
- **Schema-on-write**: phải định nghĩa schema trước, rồi mới ghi dữ liệu vào (qua ETL).
- Truy vấn SQL nhanh, dữ liệu đáng tin cậy, hỗ trợ ACID.
- Nhược điểm: chi phí lưu trữ cao, khó chứa dữ liệu bán cấu trúc hoặc phi cấu trúc (log, ảnh, JSON lồng nhau), không hợp với ML.
- Ví dụ: Snowflake, BigQuery, Amazon Redshift, Teradata.

**Data Lake (hồ dữ liệu)**

- Lưu **mọi loại dữ liệu ở dạng thô** (CSV, JSON, Parquet, ảnh, log…) trên object storage giá rẻ.
- **Schema-on-read**: cứ đổ dữ liệu vào trước, khi đọc mới áp schema (thường đi theo ELT).
- Ưu điểm: rẻ, dễ mở rộng, linh hoạt, hợp với Data Science và ML.
- Nhược điểm: không có ACID, khó quản trị, dễ biến thành **"data swamp"** (đầm lầy dữ liệu: nhiều dữ liệu nhưng không ai biết dữ liệu nào đáng tin).
- Ví dụ: Amazon S3, Azure Data Lake Storage, Google Cloud Storage, HDFS.

**Lakehouse**

- **Kết hợp cả hai**: lưu trữ rẻ và linh hoạt như Data Lake, nhưng có các tính năng của Warehouse như ACID transaction, schema enforcement, time travel và truy vấn SQL hiệu năng cao.
- Có được nhờ **open table format** đặt lên trên file Parquet: Delta Lake, Apache Iceberg, Apache Hudi.
- Một nền tảng dùng chung cho cả BI lẫn ML, không cần copy dữ liệu qua lại giữa lake và warehouse.
- Thường đi kèm **Medallion Architecture**: Bronze (dữ liệu thô) → Silver (đã làm sạch) → Gold (đã tổng hợp cho business).
- Ví dụ: Databricks, Snowflake với Iceberg, Microsoft Fabric.

**Bảng so sánh nhanh**

|Tiêu chí|Data Warehouse|Data Lake|Lakehouse|
|---|---|---|---|
|Loại dữ liệu|Có cấu trúc|Mọi loại|Mọi loại|
|Schema|On-write|On-read|Cả hai|
|ACID|Có|Không|Có|
|Chi phí lưu trữ|Cao|Thấp|Thấp|
|Người dùng chính|BI, Analyst|Data Scientist|Cả hai|
|Chất lượng dữ liệu|Cao|Dễ thành "swamp"|Cao (có governance)|

👉 **Câu chốt khi phỏng vấn:** _"Warehouse tối ưu cho BI nhưng đắt và cứng nhắc. Lake rẻ và linh hoạt nhưng thiếu độ tin cậy. Lakehouse ra đời để có được ưu điểm của cả hai trên cùng một tầng lưu trữ, nhờ các table format như Delta hoặc Iceberg."_
