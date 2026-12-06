Mô hình **Master-Slave** (hiện nay trong tài liệu MySQL mới gọi là **Source-Replica**) là kiến trúc sao chép dữ liệu một chiều giúp tăng khả năng chịu tải đọc (Read Scalability) và dự phòng dữ liệu. Trong đó, một máy chủ **Master** chịu trách nhiệm nhận toàn bộ lệnh ghi dữ liệu (`INSERT`, `UPDATE`, `DELETE`), sau đó đồng bộ các thay đổi này sang một hoặc nhiều máy chủ **Slave** để phục vụ các tác vụ đọc (`SELECT`).

### Cơ chế hoạt động cốt lõi

Quá trình đồng bộ từ Master sang Slave diễn ra thông qua 3 luồng (thread) chính và 2 loại tệp nhật ký (log):

1. **Ghi nhận thay đổi trên Master (Binary Log):** Khi có giao dịch làm thay đổi dữ liệu, Master thực thi và ghi lại sự kiện đó vào tệp Binary Log theo đúng thứ tự thời gian.
    
2. **Truyền tải dữ liệu (I/O Thread):** Trên máy chủ Slave, một tiến trình gọi là `I/O Thread` kết nối tới Master, đọc các sự kiện mới từ Binary Log và chép về lưu vào một tệp cục bộ trên Slave gọi là Relay Log.
    
3. **Thực thi dữ liệu trên Slave (SQL Thread):** Một tiến trình khác trên Slave là `SQL Thread` sẽ đọc các sự kiện từ Relay Log và chạy lại chính xác các câu lệnh/thay đổi đó vào cơ sở dữ liệu của Slave, giúp dữ liệu hai bên khớp nhau.
    

### Các chế độ đồng bộ phổ biến

| **Chế độ**                           | **Cơ chế xác nhận giao dịch**                                                                           | **Đặc điểm chính**                                                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Asynchronous (Bất đồng bộ)**       | Master commit xong là trả kết quả ngay cho ứng dụng, không chờ Slave.                                   | Tốc độ ghi nhanh nhất, mặc định của MySQL, nhưng có độ trễ dữ liệu (Replication Lag) và nguy cơ mất dữ liệu mới nhất nếu Master sập đột ngột. |
| **Semi-Synchronous (Bán đồng bộ)**   | Master chờ ít nhất 1 Slave xác nhận đã nhận được log vào Relay Log rồi mới báo thành công cho ứng dụng. | Cân bằng tốt giữa hiệu năng và an toàn dữ liệu; giảm thiểu rủi ro mất mát khi Master gặp sự cố.                                               |
| **Group Replication (Đồng bộ nhóm)** | Các node tự động đồng thuận giao dịch trước khi commit.                                                 | Tính sẵn sàng cao (High Availability), hỗ trợ chuyển đổi dự phòng tự động nhưng cấu hình phức tạp và độ trễ ghi cao hơn.                      |

#### 1. Asynchronous

Khi ứng dụng gửi một lệnh ghi (`INSERT`, `UPDATE`, `DELETE`) tới Master trong chế độ Async, luồng dữ liệu diễn ra theo trình tự sau:

1. **Thực thi trên Storage Engine (InnoDB):** Master thực hiện thay đổi dữ liệu trong bộ nhớ và ghi vào Redo Log / Undo Log của InnoDB.
    
2. **Ghi vào Binary Log (Binlog):** Ngay trước khi hoàn tất giao dịch, Master ghi sự kiện thay đổi này vào tệp **Binary Log** trên ổ đĩa của chính nó.
    
3. **Commit và phản hồi ngay lập tức:** Master chốt giao dịch (Commit) và trả kết quả `OK` về cho ứng dụng. Tại thời điểm ứng dụng nhận được thông báo thành công, dữ liệu vẫn **chỉ nằm trên Master**.
    
4. **Slave kéo dữ liệu (Pull model):** Ở một tiến trình tách biệt, `I/O Thread` trên Slave duy trì kết nối liên tục với Master. Khi thấy Binlog trên Master có sự kiện mới, `I/O Thread` tải dữ liệu đó về và ghi vào **Relay Log** trên ổ đĩa của Slave.
    
5. **Slave áp dụng thay đổi:** `SQL Thread` trên Slave đọc tuần tự từng sự kiện từ Relay Log và thực thi lại vào cơ sở dữ liệu cục bộ của Slave.

> Thời gian ở binlog của replicas sẽ chậm hơn ở master và có thể không đồng bộ kịp nếu master vừa commit xong thì chết. Nên cân nhắc bài toán CDC trên replicas thay vì master.
> Nếu replicas bị miss binlog từ master, nó sẽ phải snapshot từ master sang và tiếp tục đọc binlog sau đó.

### Lợi ích và Hạn chế thực tế

**Lợi ích:**

- **Tối ưu hiệu năng đọc (Read Scaling):** Ứng dụng tách luồng truy vấn—đẩy toàn bộ lệnh ghi vào Master và chia tải lệnh đọc ra nhiều Slave, cực kỳ hiệu quả cho các hệ thống có tỷ lệ đọc lớn hơn ghi (ví dụ: đọc báo, thương mại điện tử).
    
- **Sao lưu không gián đoạn:** Quản trị viên có thể chạy lệnh backup (`mysqldump`) trực tiếp trên Slave mà không làm khóa bảng hay ảnh hưởng đến hiệu năng của Master đang phục vụ người dùng.
    
- **Dự phòng sự cố (Failover):** Khi Master gặp lỗi phần cứng, một máy Slave có thể được nâng cấp (promote) lên làm Master mới để duy trì hoạt động hệ thống.
    

**Hạn chế:**

- **Độ trễ đồng bộ (Replication Lag):** Khi lượng ghi trên Master quá lớn, Slave có thể xử lý không kịp, dẫn đến việc người dùng vừa cập nhật dữ liệu xong nhưng tải lại trang (đọc từ Slave) vẫn thấy dữ liệu cũ.
    
- **Không chia tải được lệnh ghi:** Mọi thao tác ghi vẫn tập trung vào một node Master duy nhất, nên nút thắt cổ chai về ghi vẫn tồn tại.
    
- **Chuyển đổi thủ công:** Ở mô hình Master-Slave thuần túy, nếu Master chết, hệ thống không tự động chuyển Slave lên thay thế mà cần can thiệp thủ công hoặc dùng thêm công cụ điều phối bên ngoài (như Orchestrator, ProxySQL, MHA).