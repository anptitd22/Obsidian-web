### 1. Tổng quan về MinIO AIStor

- **Định nghĩa**: MinIO AIStor là hệ thống lưu trữ dữ liệu quy mô Exascale (Exascale data store) được tối ưu cho các khối lượng công việc AI đòi hỏi hiệu năng cao (high-performance AI workloads).
- **Đa giao thức trên một Endpoint duy nhất (Single Unified Endpoint)**: Chỉ từ một cụm triển khai và một địa chỉ endpoint duy nhất, AIStor phục vụ đồng thời 4 bề mặt giao tiếp mà không cần cài đặt thêm hệ thống hay gateway phụ trợ:
    - **S3 API**: Chuẩn lưu trữ đối tượng (Object Storage), tương thích hoàn toàn với hệ sinh thái S3.
    - **AIStor Tables (Apache Iceberg REST Catalog)**: Cung cấp catalog dạng bảng trực tiếp từ chính object store mà không cần cơ sở dữ liệu metadata hay dịch vụ catalog độc lập.
    - **S3 over RDMA**: Cho phép đọc thẳng dữ liệu đối tượng vào bộ nhớ GPU qua hạ tầng RDMA (GPU-direct transfers), loại bỏ hoàn toàn việc gói tin phải đi qua kernel network stack của hệ điều hành, tối ưu tốc độ huấn luyện/suy luận AI.
    - **Giao thức truyền file (FTP, FTPS, SFTP)**: Cho phép các client truyền file truyền thống truy cập trực tiếp vào các bucket mà không cần qua tầng export hoặc gateway trung gian.

---

### 2. Kiến trúc Cụm Production & Server Pool

![[Pasted image 20261203233854.png]]

- **Quy chuẩn triển khai Production**:
    - Yêu cầu **tối thiểu 8 máy chủ (hosts/nodes)** với tài nguyên phần cứng đồng nhất hoàn toàn (homogeneous) về năng lực tính toán (compute), bộ nhớ (memory), mạng (network) và dung lượng lưu trữ (storage).
- **Server Pool**:
    - 8 host có cấu hình giống hệt nhau này tập hợp lại thành **một Server Pool**.
    - AIStor trừu tượng hóa toàn bộ tài nguyên tính toán, RAM và ổ đĩa của cả pool để hiển thị trước client như **một không gian tên duy nhất (Single Namespace / One Object Store)** chứ không phải 8 máy chủ phân mảnh.
- **Erasure Sets trong Pool**:
    - Mỗi Server Pool được chia thành một hoặc nhiều **Erasure Set** để phân bổ dữ liệu và shard dự phòng theo thuật toán mã hóa xóa.
- **Bảo vệ trên Kubernetes (Spread Zones)**:
    - Trong môi trường Kubernetes, AIStor hỗ trợ cấu hình **Spread Zones** để phân tán các Pods trải đều qua các vùng chịu lỗi độc lập (như các rack hoặc Availability Zones khác nhau), hạn chế tối đa nguy cơ gián đoạn dịch vụ khi xảy ra sự cố phần cứng cục bộ.

---

### 3. Mô hình Mạng, Định tuyến & Phân tán (Distributed Topology)

![[Pasted image 20261203233947.png]]

- **Bức tranh toàn cảnh phân tán (Complete Topology)**:
    - Mỗi node trong cụm AIStor đều nắm giữ đầy đủ sơ đồ cấu trúc của toàn hệ thống phân tán, do đó một ứng dụng có thể kết nối và gửi yêu cầu tới bất kỳ node nào trong cluster.
- **Vai trò của Load Balancer**:
    - **Khuyến nghị thiết kế**: Ứng dụng client **không nên** tự quản lý danh sách kết nối đến từng node, vì khi cụm thay đổi topology (thêm bớt máy chủ), ứng dụng sẽ phải cập nhật lại cấu hình.
    - Các hệ thống Production bắt buộc phải đặt một **Load Balancer** (hoặc thành phần network control plane tương đương) đứng trước cụm AIStor.
- **Luồng xử lý yêu cầu (Request Flow)**:
    1. Client gửi request (ví dụ: S3 API PUT/GET) đến địa chỉ của Load Balancer.
    2. Load Balancer chọn ngẫu nhiên hoặc cân bằng tải để chuyển request tới **bất kỳ node nào** trong cụm.
    3. Node tiếp nhận đầu tiên sẽ tự động điều phối và xử lý toàn bộ lưu lượng nội bộ giữa các node (internode traffic) để hoàn thành tác vụ.

---

### 4. Khả năng Tương thích & Client SDKs

![[Pasted image 20261203234014.png]]

- **Thư viện S3 phổ thông**: Ứng dụng client có thể kết nối với AIStor bằng bất kỳ SDK hoặc thư viện chuẩn S3 nào (chẳng hạn như `aws-sdk`, `boto3`,...).
- **MinIO SDKs**:
    - MinIO cung cấp bộ thư viện chính thức cho nhiều ngôn ngữ lập trình như **Go (`minio-go`), Python (`minio-py`), Java (`minio-java`), .NET (`minio-dotnet`)**.
    - Riêng các SDK cho **Go, C++, Rust và Python** đã được tích hợp sẵn khả năng giao tiếp qua **S3 over RDMA** để phục vụ việc chuyển dữ liệu trực tiếp vào GPU.

---

### 5. Cơ chế Mở rộng Cụm (Pool Expansion / Scaling)

![[Pasted image 20261203234036.png]]

- **Nguyên lý mở rộng**:
    - AIStor tăng dung lượng lưu trữ khả dụng bằng cách bổ sung thêm các **Server Pool mới** (Pool Expansion).
    - Mỗi pool mới được thêm vào là một nhóm node độc lập và sở hữu các erasure set riêng của chính nó.
- **Quy trình khi mở rộng**:
    - Khi thêm pool mới, cần cập nhật thông tin cấu trúc topology mới này cho **toàn bộ các node** trong hệ thống.
    - Đồng thời, cần cập nhật cấu hình hostname trên Load Balancer để đảm bảo lưu lượng truy cập được chia đều qua cả các node mới.
- **Định tuyến trong cụm Multi-Pool**:
    - Khi client gửi yêu cầu ghi (PUT request), node tiếp nhận yêu cầu sẽ tự động tính toán để xác định pool nào nắm giữ erasure set phù hợp cho khóa (key) của đối tượng đó.
    - Sau đó, node tiếp nhận sẽ phân chia và ghi các shard của đối tượng trải đều lên các ổ đĩa thuộc pool đã chọn.
    - Không gian tên vẫn được duy trì duy nhất (Single Namespace), ứng dụng phía ngoài hoàn toàn không nhận thấy sự phân chia giữa các pool.