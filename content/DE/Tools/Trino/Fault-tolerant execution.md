### 1. Fault-Tolerant Execution (FTE) là gì?

- **Vấn đề:** Mặc định, nếu một Trino worker bị sập hoặc hết tài nguyên giữa chừng, toàn bộ query sẽ lỗi và phải chạy lại thủ công. Query chạy càng lâu thì rủi ro gặp sự cố càng lớn.
    
- **Cơ chế hoạt động:** FTE cho phép Trino ghi tạm (_spool_) dữ liệu trung gian giữa các bước thực thi (_intermediate exchange data_) ra bên ngoài. Nếu có worker gặp sự cố, Trino sẽ tự động chạy lại query hoặc chỉ chạy lại phần task bị lỗi bằng cách tái sử dụng dữ liệu đã lưu tạm, giúp hoàn tất truy vấn mà không cần chạy lại từ đầu.
    
- **Giới hạn:** Cơ chế này không áp dụng cho lỗi cú pháp SQL hay lỗi logic từ phía người dùng. Ngoài ra, connector sử dụng phải hỗ trợ FTE (hỗ trợ tốt trên Hive, Iceberg, Delta Lake, BigQuery, MySQL, PostgreSQL, Oracle, SQL Server, Redshift, MongoDB...).
    

### 2. Hai chế độ Retry Policy (`retry-policy`)

Mặc định tính năng này tắt (`NONE`). Bạn bật bằng cách cấu hình `retry-policy` sang một trong hai chế độ sau:

|**Chế độ**|**Cơ chế**|**Trường hợp phù hợp**|**Yêu cầu lưu trữ & Lưu ý**|
|---|---|---|---|
|**`QUERY`**|Tự động chạy lại **toàn bộ query** khi có lỗi trên worker.|Cluster xử lý nhiều query nhỏ, thời gian chạy ngắn.|Mặc định dùng RAM của Coordinator (`exchange.deduplication-buffer-size = 32MB`). Nếu dữ liệu trả về lớn hơn 32MB sẽ báo lỗi trừ khi cấu hình thêm Exchange Manager.|
|**`TASK`**|Chỉ chạy lại **từng task riêng lẻ** bị lỗi.|Các batch query lớn, phức tạp, chạy lâu.|**Bắt buộc** cấu hình Exchange Manager. Làm tăng độ trễ (latency) cho query nhỏ nên khuyến nghị tách riêng cluster cho batch lớn.|

- **Lưu ý tránh treo OOM ở chế độ `TASK`:** Nếu bạn có cấu hình thủ công trong `config.properties`, hãy đặt `task.low-memory-killer.policy = total-reservation-on-blocked-nodes` để Trino có thể tự hủy các task bị nghẽn bộ nhớ khi cluster hết RAM.
    

### 3. Bảo mật & Giới hạn thử lại (Retry Limits)

- **Mã hóa tự động (`fault-tolerant-execution.exchange-encryption-enabled = true`):** Toàn bộ dữ liệu spool đều được mã hóa bằng một khóa ngẫu nhiên sinh riêng cho từng query và tự hủy sau khi query hoàn tất (ngay cả admin của hệ thống lưu trữ cũng không đọc được).
    
- **Các tham số kiểm soát Retry:**
    
    - `query-retry-attempts` / `task-retry-attempts-per-task`: Số lần thử lại tối đa trước khi đánh dấu lỗi hẳn (mặc định `4`).
        
    - `retry-initial-delay` (`10s`), `retry-max-delay` (`1m`), `retry-delay-scale-factor` (`2.0`): Thời gian chờ giữa các lần thử lại sẽ tăng theo cấp số nhân (10s $\rightarrow$ 20s $\rightarrow$ 40s $\rightarrow$ 60s).
        

### 4. Tinh chỉnh Task & Cấp phát Node (Dành cho chế độ `TASK`)

- **Task Sizing (Kích thước Task):**
    
    - Task quá nhỏ sẽ tốn nhiều tài nguyên để điều phối; task quá lớn lại dễ làm tràn RAM của một node.
        
    - Trino mặc định đọc theo chuẩn `fault-tolerant-execution-standard-split-size = 64MB` (tối đa `2048` splits/task) và hỗ trợ **Adaptive Sizing** (tự động tăng dần kích thước task từ `512MB` cho tác vụ tính toán / `4GB` cho tác vụ ghi lên tối đa `50GB` với hệ số `1.26` sau mỗi `64` task).
        
- **Node Allocation (`fault-tolerant-execution-task-memory = 5GB`):**
    
    - Đây là mức RAM ước tính ban đầu để Trino xếp lịch (_bin-packing_) task vào các worker. Nếu task bị chết vì tràn RAM, ở lần chạy lại tiếp theo Trino sẽ ưu tiên cấp **toàn bộ tài nguyên của một node** (_full node_) cho riêng task đó.
        

### 5. Exchange Manager (`etc/exchange-manager.properties`)

- **Vai trò:** Là thành phần quản lý việc đọc/ghi dữ liệu spool ra hệ thống lưu trữ ngoài. File cấu hình này phải được đặt trên **cả Coordinator và toàn bộ Worker nodes**.
    
- **Các hệ thống lưu trữ hỗ trợ:**
    
    - `exchange-manager.name=filesystem`:
        
        - **AWS S3 & S3-compatible (như MinIO):** Có thể khai báo nhiều bucket trong `exchange.base-directories` (cách nhau bởi dấu phẩy) để chia tải I/O nếu gặp lỗi giới hạn request rate từ S3.
            
        - **Google Cloud Storage (GCS):** Dùng giao thức tương thích S3 với endpoint `[https://storage.googleapis.com](https://storage.googleapis.com)` kèm cặp khóa HMAC (`aws-access-key`/`aws-secret-key`) và file JSON của Service Account.
            
        - **Azure Blob Storage:** Dùng giao thức `abfs://...` kèm `connection-string` hoặc `endpoint` (lưu ý: chỉ dùng Azure Blob Storage, không dùng Azure Data Lake Storage).
            
        - **Local Filesystem:** Chỉ dùng cho môi trường dev/test 1 node hoặc thư mục mạng dùng chung cho mọi node.
            
    - `exchange-manager.name=hdfs`: Dùng cho HDFS, cần trỏ `hdfs.config.resources` tới file `core-site.xml`.
        
- **Tối ưu & Vận hành:**
    
    - Dữ liệu spool mặc định được nén bằng **LZ4** (`exchange.compression-codec`) để giảm tải I/O mạng và đĩa.
        
    - Nên cấu hình **Bucket Lifecycle Rule** trên S3/GCS/Azure để tự động xóa các file tạm bị bỏ rơi trong trường hợp node bị sập đột ngột.