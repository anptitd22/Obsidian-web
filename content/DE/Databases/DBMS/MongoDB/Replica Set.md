Trong MongoDB, mô hình Master-Slave truyền thống đã bị loại bỏ hoàn toàn từ phiên bản 4.0 và được thay thế bằng kiến trúc **Replica Set (Cụm bản sao)** với hai vai trò chính là **Primary** (tương đương Master) và **Secondary** (tương đương Slave).

Điểm khác biệt lớn nhất của MongoDB so với MySQL và PostgreSQL là **tính năng tự động bầu chọn (Automatic Failover) được tích hợp sẵn ngay trong lõi**, không cần cài đặt thêm công cụ điều phối bên ngoài.

### Cơ chế hoạt động cốt lõi (Oplog & Heartbeat)

Một cụm Replica Set chuẩn thường gồm ít nhất **3 thành viên (nodes)** (hoặc 2 node dữ liệu + 1 node trọng tài Arbiter) để đảm bảo nguyên tắc đa số (Quorum):

1. **Ghi nhận trên Primary & Oplog (Operations Log):**
    
    - Tất cả thao tác ghi (`insert`, `update`, `delete`) mặc định đều đi vào một node **Primary** duy nhất.
        
    - Khi Primary thực hiện một thay đổi dữ liệu, nó đồng thời ghi lại thao tác đó vào một bộ sưu tập đặc biệt có kích thước cố định (capped collection) tên là **`local.oplog.rs`** (Oplog).
        
    - Khác với SQL statement, mỗi bản ghi trong Oplog có tính **lũy đẳng (Idempotent)**—nghĩa là nếu Secondary chạy lại cùng một bản ghi Oplog nhiều lần, kết quả dữ liệu vẫn giống hệt nhau.
        
2. **Đồng bộ bất đồng bộ sang Secondary:**
    
    - Các node **Secondary** liên tục kéo (pull) các bản ghi mới từ Oplog của Primary (hoặc từ một Secondary khác nếu bật tính năng _Chained Replication_) về Oplog cục bộ của mình và áp dụng lại lên dữ liệu.
        
    - Mặc định, ứng dụng cũng chỉ đọc từ Primary để đảm bảo tính nhất quán cao nhất, nhưng bạn có thể cấu hình `Read Preference` (như `secondaryPreferred`) để chia tải đọc sang các Secondary.
        
3. **Giám sát và Tự động bầu chọn (Heartbeat & Election):**
    
    - Các node trong cụm gửi tín hiệu kiểm tra sức khỏe (**Heartbeat**) cho nhau mỗi **2 giây**.
        
    - Nếu Primary không phản hồi quá **10 giây** (`electionTimeoutMillis`), các node Secondary còn lại tự động tổ chức một cuộc bầu chọn dựa trên thuật toán đồng thuận (tương tự Raft). Node nào có dữ liệu Oplog mới nhất và đạt được phiếu bầu của **đa số thành viên trong cụm (Majority)** sẽ tự động lên làm Primary mới chỉ sau vài giây.
        

### Kiểm soát độ an toàn dữ liệu (`Write Concern`)

Thay vì cấu hình cứng chế độ Async hay Sync ở cấp độ server như MySQL/PostgreSQL, MongoDB cho phép ứng dụng quyết định mức độ đồng bộ **ngay trên từng câu lệnh ghi** thông qua tham số **`w` (Write Concern)**:

|**Giá trị Write Concern**|**Cơ chế xác nhận**|**Đặc điểm & Mức độ an toàn**|
|---|---|---|
|**`w: 1`** (Mặc định trước 5.0)|Primary ghi xong vào RAM/Oplog của chính nó là trả kết quả ngay (Asynchronous thuần túy).|Tốc độ nhanh nhất, nhưng có nguy cơ bị **Rollback** (mất dữ liệu) nếu Primary sập trước khi kịp đẩy Oplog sang Secondary.|
|**`w: "majority"`** (Mặc định từ MongoDB 5.0+)|Primary chờ **đa số các node trong cụm** (ví dụ 2/3 node) ghi nhận thành công vào Oplog rồi mới báo hoàn tất cho ứng dụng.|Tương đương Semi-Synchronous đa node; đảm bảo dữ liệu không bao giờ bị mất khi có sự cố chuyển đổi Primary (Failover).|
|**`j: true` (Journaling)**|Bắt buộc dữ liệu phải được ghi chắc chắn xuống tệp **Journal** trên ổ cứng (tương đương WAL/Redo Log) chứ không chỉ nằm trên RAM.|Chống mất dữ liệu ngay cả khi cả cụm máy chủ bị mất điện đột ngột.|

### Cơ chế Rollback đặc trưng của MongoDB

Nếu bạn dùng chế độ bất đồng bộ (`w: 1`) và gặp sự cố:

1. Primary ghi nhận giao dịch A vào Oplog nhưng chưa kịp đồng bộ sang Secondary thì bị mất mạng/sập.
    
2. Các Secondary bầu một node khác lên làm Primary mới và tiếp tục nhận giao dịch B, C.
    
3. Khi Primary cũ sống lại và gia nhập lại cụm với tư cách Secondary, nó phát hiện mình có giao dịch A không hề tồn tại trên Primary mới.
    
4. MongoDB sẽ tự động thực hiện **Rollback**: hoàn tác giao dịch A trên node cũ để đồng bộ lại với Primary mới, đồng thời xuất dữ liệu của giao dịch A ra một tệp BSON riêng trong thư mục `rollback/` để quản trị viên tự kiểm tra hoặc khôi phục thủ công nếu cần.