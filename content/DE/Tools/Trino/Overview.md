## What Trino is not

Vì nhiều thành viên trong cộng đồng gọi Trino là cơ sở dữ liệu nên việc bắt đầu bằng định nghĩa về những gì về Trino không phải là là điều hợp lý. 

Đừng nhầm lẫn việc Trino hiểu SQL với việc nó cung cấp các tính năng của một cơ sở dữ liệu chuẩn. Trino không phải là một cơ sở dữ liệu quan hệ đa năng. Nó không phải là sự thay thế cho các cơ sở dữ liệu như MySQL, PostgreSQL hay Oracle. Trino không được thiết kế để xử lý Online Transaction Processing (OLTP). Điều này cũng đúng với nhiều cơ sở dữ liệu khác được thiết kế và tối ưu hóa cho kho dữ liệu hoặc phân tích.

## What Trino is

Trino là một công cụ được thiết kế để truy vấn hiệu quả khối lượng dữ liệu khổng lồ bằng các truy vấn phân tán. Nếu bạn làm việc với hàng terabyte hoặc petabyte dữ liệu, rất có thể bạn đang sử dụng các công cụ tương tác với Hadoop và HDFS. Trino được thiết kế như một giải pháp thay thế cho các công cụ truy vấn HDFS bằng các pipeline của các tác vụ MapReduce, chẳng hạn như Hive hoặc Pig, nhưng Trino không chỉ giới hạn ở việc truy cập HDFS. Trino có thể và đã được mở rộng để hoạt động trên nhiều loại nguồn dữ liệu khác nhau, bao gồm cơ sở dữ liệu quan hệ truyền thống và các nguồn dữ liệu khác như Cassandra.

Trino là một công cụ truy vấn tuân thủ chuẩn ANSI SQL. Việc tuân thủ tiêu chuẩn này cho phép người dùng Trino tích hợp các công cụ dữ liệu yêu thích của họ, bao gồm các công cụ BI và ETL, với bất kỳ nguồn dữ liệu nào.

Trino được thiết kế để xử lý kho dữ liệu và phân tích: phân tích dữ liệu, tổng hợp lượng lớn dữ liệu và tạo báo cáo. Các khối lượng công việc này thường được phân loại là Online Analytical Processing (OLAP).

[[DE/Tools/Trino/Architecture|Architecture]]

[[DE/Tools/Trino/Connector/Overview|Connector_Overview]]

[[UDFs]]

[[Fault-tolerant execution]]

[[DE/Tools/Trino/Pushdown|Pushdown]]

[[Distributed sort]], [[Dynamic filtering]], [[Cost-Based Optimizations]]

[[Resource groups]]

[[DE/Tools/Trino/Security|Security]]