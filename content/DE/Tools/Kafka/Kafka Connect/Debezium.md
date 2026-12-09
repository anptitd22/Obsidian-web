
>**Debezium** là một nền tảng mã nguồn mở (do Red Hat phát triển) chuyên dùng để thực hiện Change Data Capture (CDC). Nó biến cơ sở dữ liệu truyền thống thành các luồng sự kiện (event streams), giúp các hệ thống khác phản ứng ngay lập tức mỗi khi dữ liệu có thao tác thêm (`INSERT`), sửa (`UPDATE`), hoặc xóa (`DELETE`).

**Kafka Connect chính là môi trường chạy (runtime) gốc và phổ biến nhất** của Debezium — các connector của Debezium ban đầu được thiết kế tuân theo chuẩn API của Kafka Connect.

![[Pasted image 20261210005007.png]]

### Cách cả hai chia việc với nhau

Khi ghép đôi, mỗi thành phần đảm nhận một lớp trách nhiệm tách biệt:

- **Debezium (Phần lõi đọc dữ liệu):** Đóng vai trò là **Source Connector plugin** (như `debezium-connector-postgres`, `debezium-connector-mysql`). Nhiệm vụ duy nhất của nó là kết nối vào database, đọc transaction log (WAL?, binlog trên MySQL), giải mã cấu trúc nhị phân và biến thành định dạng bản ghi trung gian của Kafka Connect (`SourceRecord`).
    
- **Kafka Connect (Phần hạ tầng vận hành):** Đóng vai trò là **khung xương sống (execution framework)** chạy các plugin của Debezium. Nó gánh toàn bộ các bài toán khó về hệ thống phân tán mà Debezium không tự làm:
    
    - **Lưu trữ Offset & Config:** Tự động ghi nhận Debezium đã đọc tới vị trí log nào vào các topic nội bộ của Kafka (`connect-offsets`, `connect-configs`). Nếu worker bị sập, node khác tự khôi phục đúng vị trí đó.
        
    - **Chịu lỗi & Mở rộng (Fault Tolerance & Scaling):** Chạy cụm nhiều worker (Distributed mode). Khi một worker chết, Kafka Connect tự động cân bằng lại (rebalance) và chuyển task của Debezium sang worker còn sống.
        
    - **Chuyển đổi dữ liệu (Converters & SMT):** Hỗ trợ sẵn việc serialize dữ liệu sang Avro, Protobuf hoặc JSON (kết hợp với Schema Registry) và biến đổi nhẹ dữ liệu trước khi đẩy vào Kafka topic.
        
    - **Quản lý qua REST API:** Cung cấp sẵn các endpoint HTTP (`POST /connectors`, `PUT /connectors/.../config`) để bật, tắt, tạm dừng hoặc cập nhật cấu hình Debezium mà không cần khởi động lại cụm.
        

### Tóm gọn mối quan hệ

|Thành phần|Vai trò trong kiến trúc|
|---|---|
|**Kafka Connect**|**"Cái khung" (Runtime / Orchestrator):** Quản lý vòng đời, cluster, phân tán task, lưu offset và kết nối vào Kafka broker.|
|**Debezium**|**"Cái ruột" (Database Log Reader):** Hiểu ngôn ngữ riêng của từng loại database để bóc tách thay đổi dữ liệu theo thời gian thực.|

Vì Kafka Connect đã lo hết phần quản lý cluster và offset, bạn có thể ghép nối tiếp với các **Sink Connector** có sẵn (như Iceberg Sink, JDBC Sink, Elasticsearch Sink) để đẩy dữ liệu từ Kafka thẳng xuống Data Lakehouse hoặc kho lưu trữ đích mà không cần viết thêm service trung gian.