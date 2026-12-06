Trong PostgreSQL, mô hình Master-Slave (tài liệu chính thức gọi là **Primary – Standby**) hoạt động dựa trên việc truyền trực tiếp **WAL (Write-Ahead Log)** ở cấp độ vật lý (Physical Replication), thay vì ghi lại từng câu lệnh SQL hay từng dòng logic như Binary Log của MySQL.

![[Pasted image 20261205182919.png]]

### Cơ chế hoạt động cốt lõi (Streaming Replication)

Thay vì dùng Binlog và Relay Log như MySQL, PostgreSQL dùng chung một định dạng nhật ký duy nhất là **WAL (Write-Ahead Log)** để vừa đảm bảo khôi phục dữ liệu sau sự cố, vừa đồng bộ sang máy Standby thông qua 3 tiến trình chuyên biệt:

1. **Ghi nhận thay đổi trên Primary (WAL):** Mọi thay đổi dữ liệu đều được ghi tuần tự vào các tệp WAL (mỗi tệp mặc định 16MB) trên ổ đĩa của Primary trước khi ghi vào tệp dữ liệu chính.
    
2. **Gửi luồng WAL (`walsender`):** Trên máy Primary, mỗi khi có một máy Standby kết nối tới, Primary sinh ra một tiến trình nền gọi là `walsender`. Tiến trình này đọc các bản ghi WAL mới nhất và đẩy trực tiếp qua mạng tới Standby.
    
3. **Nhận luồng WAL (`walreceiver`):** Trên máy Standby, tiến trình `walreceiver` nhận luồng dữ liệu từ mạng và ghi ngay xuống tệp WAL cục bộ của Standby.
    
4. **Áp dụng dữ liệu (`startup` / Recovery process):** Tiến trình khôi phục trên Standby đọc các bản ghi WAL vừa nhận được và áp dụng trực tiếp vào các khối dữ liệu vật lý (data blocks/pages) trên ổ đĩa của Standby.
    

_(Lưu ý: Để máy Standby vừa nhận dữ liệu vừa cho phép người dùng chạy truy vấn `SELECT`, cấu hình `hot_standby = on` phải được bật—đây là mặc định từ PostgreSQL 9.0 trở lên)._

### Hai loại Replication trong PostgreSQL

PostgreSQL phân tách rõ ràng hai cơ chế sao chép tùy thuộc vào bài toán hạ tầng:

|**Đặc điểm**|**Physical Streaming Replication (Vật lý)**|**Logical Replication (Logic)**|
|---|---|---|
|**Cách thức truyền**|Sao chép từng byte thay đổi ở cấp độ khối đĩa (disk block) thông qua WAL.|Giải mã WAL thành các thay đổi cấp độ dòng dữ liệu (`INSERT`, `UPDATE`, `DELETE`) theo mô hình **Publisher – Subscriber**.|
|**Phạm vi sao chép**|**Toàn bộ cụm database (Instance)** — không thể chọn lọc từng bảng hay từng DB lẻ.|**Linh hoạt từng bảng hoặc từng database** cụ thể.|
|**Trạng thái Standby**|Chỉ đọc (Read-only hoàn toàn), không thể ghi dữ liệu cục bộ.|Vẫn có thể ghi dữ liệu cục bộ vào các bảng khác trên Subscriber.|
|**Yêu cầu phiên bản**|Bắt buộc cùng phiên bản chính (Major version, ví dụ cùng bản 16) và cùng kiến trúc CPU.|Có thể đồng bộ giữa các phiên bản PostgreSQL khác nhau (ví dụ nâng cấp từ PG 14 lên PG 17 không downtime).|

### Các chế độ đồng bộ (`synchronous_commit`)

Điểm mạnh của PostgreSQL là bạn có thể cấu hình mức độ đồng bộ **linh hoạt cho từng giao dịch** thông qua tham số `synchronous_commit` kết hợp với danh sách máy chờ `synchronous_standby_names`:

- **`off` / `local` (Asynchronous - Mặc định):** Primary commit xong là trả kết quả ngay cho ứng dụng. Tốc độ nhanh nhất nhưng có nguy cơ mất vài giao dịch cuối cùng nếu Primary sập.
    
- **`remote_write`:** Primary chờ Standby nhận được dữ liệu WAL và đẩy vào bộ nhớ đệm của hệ điều hành (OS cache) rồi mới trả kết quả.
    
- **`on` (Synchronous chuẩn):** Primary chờ Standby nhận WAL và **ghi chắc chắn xuống ổ đĩa vật lý (`fsync`)** rồi mới báo thành công cho ứng dụng (tương đương Semi-Sync nâng cao của MySQL).
    
- **`remote_apply` (Fully Synchronous):** Primary chờ Standby nhận WAL, ghi xuống đĩa **và áp dụng xong vào bảng dữ liệu** (sẵn sàng để đọc thấy ngay) rồi mới báo thành công. Đảm bảo tính nhất quán tuyệt đối (Read-after-Write consistency) nhưng độ trễ ghi cao nhất.

>Nếu Standby đơ quá lâu mà lượng ghi trên Primary lớn, ổ cứng chứa thư mục `pg_wal` trên Primary sẽ đầy 100%, khiến **Primary tự động sập (PANIC / Shutdown)** để bảo vệ dữ liệu.
>-> Sử dụng `wal_keep_size` để giữ size tệp WAL nhất định bảo vệ primary nhưng slave sẽ phải backup lại toàn bộ dữ liệu khi bị miss WAL

