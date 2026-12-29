**RabbitMQ là message broker**: nhận message, định tuyến đến queue, xóa sau khi consumer xử lý xong. **Kafka là event log phân tán**: ghi sự kiện vào log, giữ lại theo thời hạn, và nhiều consumer có thể đọc lại độc lập. Hầu hết khác biệt bên dưới bắt nguồn từ điểm này.

|Tiêu chí|RabbitMQ|Kafka|
|---|---|---|
|Mô hình|Exchange → queue → consumer|Topic chia thành partition, đọc theo offset|
|Cách giao|Broker chủ động đẩy (push)|Consumer tự kéo (pull)|
|Sau khi xử lý|Message bị xóa khỏi queue|Message còn lại đến hết thời hạn lưu|
|Đọc lại dữ liệu cũ|Không với queue thường, có với Streams|Có, là thế mạnh chính|
|Định tuyến|Linh hoạt: direct, topic, fanout, headers|Đơn giản: theo topic và key|
|Thứ tự|Theo queue, có thể lệch khi nhiều consumer hoặc gửi lại|Đảm bảo trong từng partition|
|Thông lượng|Thường hàng chục nghìn msg/s|Có thể hàng trăm nghìn đến hàng triệu msg/s|
|Độ trễ|Rất thấp khi queue ngắn|Thấp, đổi lấy batching để tăng thông lượng|
|Mở rộng|Thêm queue, consumer|Thêm partition, broker|
|Retry, TTL, ưu tiên|Có sẵn nhiều|Thường phải tự thiết kế nhiều hơn|
|Giao thức|AMQP, MQTT, STOMP|Giao thức riêng|
|Vận hành|Dễ bắt đầu|Phức tạp hơn: partition, retention, rebalance|

Số thông lượng chỉ là mức tham khảo, vì còn phụ thuộc vào kích thước message, replication và phần cứng.

**Ranh giới đang mờ dần**

- **Kafka làm được queue:** từ bản 4.2, Share Groups đã dùng được cho production, và bản 4.4 bổ sung dead-letter queue. Đổi lại, bạn mất đảm bảo thứ tự trong partition. [kafka.apache.org +2](https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement?from_theconsensus=1)
- **Kafka bớt cồng kềnh:** ZooKeeper không còn cần thiết kể từ bản 4.0. [kafka.apache.org](https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/)
- **RabbitMQ có Streams:** kiểu log cho phép đọc lại. Khi cần độ bền dữ liệu, hãy dùng quorum queue hoặc stream, vì classic queue ở dòng 4.x không còn được nhân bản. [github](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.0.1)

**Chọn RabbitMQ khi**

- Cần xử lý tác vụ nền: gửi email, tạo PDF, xử lý ảnh.
- Cần định tuyến phức tạp, request/reply, retry hoặc độ ưu tiên.
- Tải vừa phải và đội ngũ nhỏ.

**Chọn Kafka khi**

- Nhiều hệ thống cùng đọc một luồng sự kiện.
- Cần phát lại lịch sử, event sourcing, CDC hoặc phân tích thời gian thực.
- Lượng dữ liệu rất lớn và liên tục, như log, clickstream, IoT.

Ví dụ với hệ thống bán hàng: "gửi email xác nhận đơn" hợp với RabbitMQ. Sự kiện "đơn hàng đã tạo" mà kho, phân tích và chống gian lận cùng đọc thì hợp với Kafka.