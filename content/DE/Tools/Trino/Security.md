### 1. Tổng quan Phân quyền (Access Control) trong Trino

- **Phân biệt hai khái niệm:**
    
    - **Authentication (Xác thực):** Xác minh danh tính người dùng đang kết nối (qua Password file, LDAP, OAuth2, Kerberos...).
        
    - **Authorization / Access Control (Phân quyền):** Kiểm soát user đã xác thực được phép làm gì (truy cập catalog/bảng nào, ẩn cột nào, lọc dòng nào...).
        
- **Hai cấp độ áp dụng:**
    
    1. **System Access Control (`etc/access-control.properties`):** Quản lý toàn cục trên toàn bộ cluster (catalogs, schemas, tables, functions, system sessions, impersonation...).
        
    2. **Catalog-level Access Control:** Quản lý riêng lẻ bên trong từng catalog (ví dụ đặt `hive.security=file` hoặc `sql-standard` trong file cấu hình catalog).
        

### 2. File-based Access Control (Dùng file JSON)

- **Cơ chế hoạt động:**
    
    - Khai báo các quy tắc phân quyền tĩnh trong một file JSON (ví dụ `etc/rules.json`).
        
    - Cấu hình `access-control.name=file` và `security.config-file=etc/rules.json` trong `etc/access-control.properties`. Có thể đặt thêm `security.refresh-period` để Trino tự động đọc lại file khi có thay đổi mà không cần khởi động lại cluster.
        
- **Khả năng hỗ trợ:**
    
    - Phân quyền theo `user` hoặc `group` (hỗ trợ regex) tới từng `catalog`, `schema`, `table` (các mức quyền: `all`, `read-only`, `none`, `insert`, `delete`, `ownership`...).
        
    - **Column Masking (Che giấu cột):** Biến đổi giá trị cột nhạy cảm trước khi trả về (ví dụ dùng hàm `sha256`, `null`, hoặc regex che số thẻ tín dụng).
        
    - **Row Filtering (Lọc dòng):** Tự động chèn điều kiện `WHERE` ngầm định vào câu query (ví dụ: nhân viên chi nhánh nào chỉ thấy dữ liệu của chi nhánh đó).
        
    - **Impersonation (Mạo danh):** Kiểm soát user nào được phép chạy query dưới danh nghĩa của user khác.
        
- **Ưu & Nhược điểm:** Triển khai nhanh gọn, không cần cài thêm dịch vụ ngoài; nhưng khó bảo trì khi số lượng user và bảng lớn, không có giao diện Web UI và không có sẵn hệ thống Audit Log tập trung.
    

### 3. Open Policy Agent (OPA) Access Control

- **Cơ chế hoạt động:**
    
    - Tích hợp Trino với dịch vụ OPA bên ngoài qua HTTP REST API (`access-control.name=opa`, trỏ `opa.policy.uri` tới endpoint của OPA).
        
    - Mỗi khi có truy vấn, Trino gửi ngữ cảnh (user, nhóm, loại hành động, bảng/cột mục tiêu...) sang OPA. OPA đánh giá và trả về quyết định (`allow: true/false`) hoặc các biểu thức lọc dòng/che cột. Trino hỗ trợ cơ chế đánh giá hàng loạt (_batch evaluation_) để giảm độ trễ gọi mạng.
        
- **Ngôn ngữ viết luật:** Viết bằng ngôn ngữ khai báo **Rego** (mô hình _Policy-as-Code_), dễ dàng quản lý phiên bản và kiểm thử tự động qua Git / CI-CD.
    
- **Khả năng hỗ trợ:** Mạnh về phân quyền động theo thuộc tính (**ABAC** - Attribute-Based Access Control), hỗ trợ đầy đủ Row Filtering và Column Masking.
    
- **Ưu & Nhược điểm:** Chuẩn cloud-native, quản lý policy tập trung dưới dạng code (GitOps), xử lý được các logic phân quyền động rất phức tạp; nhưng đội ngũ vận hành phải tự triển khai cụm OPA server và tự xây dựng giao diện quản trị nếu cần.
    

### 4. Apache Ranger Access Control

- **Cơ chế hoạt động:**
    
    - Cài đặt plugin Apache Ranger cho Trino (`access-control.name=ranger`) kết nối tới **Ranger Admin Server**.
        
    - Các policy được đồng bộ định kỳ từ Ranger Admin về Trino Coordinator và lưu cache cục bộ để đảm bảo tốc độ kiểm tra quyền.
        
- **Khả năng hỗ trợ:**
    
    - Quản lý phân quyền tập trung qua **Web UI trực quan** cho toàn bộ hệ sinh thái dữ liệu (Trino, Hive, HDFS, Kafka...).
        
    - Hỗ trợ cả **RBAC** (phân quyền theo vai trò) và **ABAC** (phân quyền theo thẻ/tag kết hợp với Apache Atlas).
        
    - Hỗ trợ **Row-level filtering** và **Column-level masking** trực tiếp trên giao diện.
        
    - **Audit Log toàn diện:** Tự động ghi lại lịch sử ai đã truy cập bảng nào, vào lúc nào, câu lệnh gì, được phép hay bị từ chối (đẩy log về Solr, Elasticsearch hoặc HDFS).
        
- **Ưu & Nhược điểm:** Giải pháp chuẩn cho doanh nghiệp lớn (Enterprise), có giao diện trực quan cho bộ phận Data Governance / Security thao tác mà không cần biết viết code, đáp ứng tốt yêu cầu kiểm toán (compliance); nhưng kiến trúc cồng kềnh, cài đặt và vận hành phức tạp (đòi hỏi Ranger Admin, Database lưu metadata và Solr/Elasticsearch).
    

### 5. Bảng so sánh tổng hợp

|**Tiêu chí**|**File-based**|**Open Policy Agent (OPA)**|**Apache Ranger**|
|---|---|---|---|
|**Cách định nghĩa luật**|File JSON tĩnh|Code (ngôn ngữ Rego)|Giao diện Web UI / REST API|
|**Mô hình phù hợp**|Nhỏ & vừa, ít thay đổi|Cloud-native, GitOps, ABAC phức tạp|Enterprise, hệ sinh thái Hadoop/Lakehouse|
|**Row Filter & Column Mask**|Có|Có|Có|
|**Audit Log tập trung**|Không có sẵn|Tự cấu hình log từ OPA|Có sẵn, rất mạnh (Solr/ES/HDFS)|
|**Độ phức tạp vận hành**|Thấp (không cần service ngoài)|Trung bình (vận hành OPA server)|Cao (Ranger Admin + DB + Solr)|