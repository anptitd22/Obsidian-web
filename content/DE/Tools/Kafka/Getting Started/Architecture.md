![[Pasted image 20261101214342.png]]

Ở level cao hơn, trong một cụm Kafka, có thể có nhiều hơn một Broker.

![[Pasted image 20261101214447.png]]

**Luồng tổng quát:** Producer → Broker (Topic → Partition) → Consumer Group

### 1. Dữ liệu

- **Record (message/event):** đơn vị dữ liệu, gồm key, value, timestamp và headers.
- **Topic:** "kênh" logic để phân loại message, ví dụ `orders`, `payments`.
- **Partition:** phần chia nhỏ của topic, là log chỉ ghi nối tiếp. Đây là đơn vị song song hóa, và Kafka **chỉ đảm bảo thứ tự trong cùng một partition**.
- **Offset:** số thứ tự của message trong partition.
- **Segment:** file vật lý trên đĩa tạo nên partition.

### 2. Cluster

- **Broker:** server Kafka, lưu dữ liệu và phục vụ đọc/ghi.
- **Cluster:** nhóm nhiều broker chạy cùng nhau.
- **Controller:** quản lý metadata, bầu leader cho partition và xử lý khi broker chết.
- **ZooKeeper (kiến trúc cũ, trước 4.0):** hệ thống điều phối phân tán **chạy riêng bên ngoài Kafka**, thường gồm 3 hoặc 5 node.
    - Theo dõi broker nào đang sống.
    - Bầu chọn controller: một broker trong cluster giữ vai trò này.
    - Lưu metadata: danh sách topic, partition, leader/ISR, cấu hình, ACL.
    - **Không** lưu message. Offset của consumer từng lưu ở đây, nhưng từ bản 0.9 chuyển dần sang topic `__consumer_offsets`.
- **KRaft (kiến trúc mới):** cơ chế đồng thuận dựa trên Raft, có sẵn trong Kafka, thay thế ZooKeeper.
    - Một nhóm controller (**controller quorum**) tự bầu ra một active controller, các controller còn lại sẵn sàng thay thế.
    - Metadata lưu trong topic nội bộ `__cluster_metadata`.

### 3. Nhân bản (chịu lỗi)

- **Replication factor:** số bản sao của mỗi partition, thường là 3.
- **Leader replica:** bản chính, nhận ghi và mặc định phục vụ đọc.
- **Follower replica:** bản sao chép từ leader, có thể lên thay khi leader chết.
- **ISR (In-Sync Replicas):** các replica đang theo kịp leader, tính cả leader.

### 4. Client

- **Producer:** gửi message vào topic.
    - **Partitioner:** chọn partition; cùng key thì vào cùng partition (nếu số partition không đổi).
    - **acks:** mức xác nhận ghi, gồm `0`, `1`, `all`.
- **Consumer:** chủ động kéo (pull) message từ broker.
- **Consumer group:** nhóm consumer chia nhau đọc. Mỗi partition chỉ do **một** consumer trong group đọc.
- **Group coordinator:** broker quản lý group và việc **rebalance** (chia lại partition).
- **`__consumer_offsets`:** topic nội bộ lưu vị trí đã đọc của từng group.
- **Admin client:** tạo, xóa và cấu hình topic.

### 5. Hệ sinh thái

- **Kafka Connect:** đồng bộ dữ liệu với hệ thống ngoài.
    - **Source connector:** đưa dữ liệu vào Kafka.
    - **Sink connector:** đưa dữ liệu từ Kafka ra ngoài.
- **Kafka Streams:** thư viện Java xử lý stream (filter, join, aggregate).
- **MirrorMaker 2:** sao chép dữ liệu giữa các cluster.
- **Schema Registry:** quản lý schema (Avro, Protobuf, JSON). Đây là công cụ bên ngoài, phổ biến nhất là của Confluent.
- **ksqlDB:** xử lý stream bằng cú pháp giống SQL, cũng của Confluent.

### Điểm dễ nhầm

- Consumer trong group nhiều hơn partition thì **consumer dư sẽ ngồi không**.
- Message **không bị xóa sau khi đọc**, mà theo chính sách retention (thời gian/dung lượng) hoặc log compaction.
- Nhiều group đọc cùng một topic **độc lập** với nhau.
- Cấu hình bền dữ liệu thường gặp: `replication.factor=3`, `min.insync.replicas=2`, `acks=all`.