### 1. Master-Slave Replication

Trong mô hình sao chép này, một database đóng vai trò là primary server trong khi các database khác duy trì các bản sao dữ liệu của nó.

- The master database xử lý tất cả các thao tác ghi như thêm, cập nhật và xóa.

- Slave databases sao chép dữ liệu từ master chính và thường xử lý các thao tác đọc.

#### **Cơ chế đồng bộ**

**Synchronous Replication (Đồng bộ hoàn toàn)** Trong cơ chế này, dữ liệu được đảm bảo nhất quán tuyệt đối giữa primary database và replica databases tại mọi thời điểm.

- Khi có thao tác ghi, primary database phải gửi dữ liệu sang replicas và chờ tất cả (hoặc đa số) replicas ghi nhận thành công rồi mới xác nhận hoàn tất giao dịch cho ứng dụng.
    
- **Ưu điểm:** Đảm bảo không mất dữ liệu (zero data loss) ngay cả khi primary database gặp sự cố đột ngột.
    
- **Nhược điểm:** Độ trễ ghi (write latency) cao do phải chờ phản hồi qua mạng; nếu một replica bị chậm hoặc mất kết nối có thể làm nghẽn toàn bộ hệ thống.
    

**Asynchronous Replication (Đồng bộ bất đồng bộ)** Trong cơ chế này, primary database và replica databases hoạt động độc lập về mặt thời gian nhằm tối ưu tốc độ xử lý.

- Primary database thực thi thao tác ghi và trả kết quả thành công ngay lập tức cho ứng dụng, sau đó mới gửi bản sao thay đổi sang replicas ở chế độ chạy ngầm.
    
- **Ưu điểm:** Tốc độ ghi nhanh nhất, không bị ảnh hưởng bởi độ trễ mạng hay tình trạng của các replicas.
    
- **Nhược điểm:** Tồn tại độ trễ đồng bộ (replication lag) khiến dữ liệu trên replicas có thể cũ hơn primary; có nguy cơ mất các giao dịch mới nhất nếu primary sập trước khi kịp truyền dữ liệu đi.
    

**Semi-Synchronous Replication (Bán đồng bộ)** Đây là mô hình lai kết hợp giữa tính nhất quán của Synchronous và tốc độ của Asynchronous.

- Primary database chỉ cần chờ ít nhất một replica xác nhận đã nhận được dữ liệu (ghi vào log tạm thời, chưa cần thực thi xong) là có thể chốt giao dịch và phản hồi cho ứng dụng.
    
- **Ưu điểm:** Giảm thiểu tối đa rủi ro mất dữ liệu (do dữ liệu đã nằm trên ít nhất 2 máy chủ) mà không làm chậm hệ thống quá nhiều như cơ chế Synchronous.
    
- **Nhược điểm:** Vẫn có độ trễ mạng nhất định cho mỗi lệnh ghi và vẫn có thể xảy ra độ trễ đọc (replication lag) trên các replica còn lại.

### 2. Master-Master Replication / Multi-Master Replication

Trong cấu hình này, nhiều databases đóng vai trò là masters và có thể chấp nhận cả thao tác đọc và ghi.

- Các thay đổi được thực hiện trong một master database sẽ được sao chép sang master databases khác.

- Cải thiện availability và cho phép thực hiện các thao tác ghi phân tán trên nhiều máy chủ.


Liên quan:

- [[Replica Set]]
- [[DE/Databases/RDBMS/MySQL/Master - Slave|Master - Slave]]
- [[DE/Databases/RDBMS/PostgreSQL/Master - Slave|Master - Slave]]