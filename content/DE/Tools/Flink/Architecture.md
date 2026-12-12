### 1. Flink Cluster (Anatomy)

Một cụm Flink runtime bao gồm hai loại tiến trình (process) cốt lõi giao tiếp với **Client** (thành phần biên dịch code thành luồng dữ liệu và gửi lên cụm ở chế độ _attached_ để theo dõi tiến độ hoặc _detached_ để ngắt kết nối ngay):

![[Pasted image 20261213032811.png]]

![[Pasted image 20261213032946.png]]

- **JobManager (Bộ não điều phối - Master):**
    
    - Chịu trách nhiệm lập lịch task, phản hồi khi task hoàn tất hoặc gặp lỗi, điều phối checkpoint và phục hồi sự cố (_recovery_). Một cụm có thể chạy nhiều JobManager để đảm bảo High Availability (1 Leader chính và các Standby dự phòng).
        
    - Bên trong JobManager gồm 3 thành phần con:
        
        - **ResourceManager:** Quản lý việc cấp phát và thu hồi tài nguyên thông qua đơn vị **Task Slots** (tích hợp với YARN, Kubernetes hoặc Standalone). Lưu ý ở chế độ Standalone, ResourceManager chỉ chia các slot sẵn có chứ không tự khởi tạo thêm TaskManager mới.
            
        - **Dispatcher:** Cung cấp REST API để nhận job gửi lên, chạy giao diện **Flink WebUI** và khởi tạo một **JobMaster** riêng cho mỗi job mới.
            
        - **JobMaster:** Quản lý quá trình thực thi của **một JobGraph duy nhất**. Nhiều job chạy đồng thời trên cụm sẽ tương ứng với nhiều JobMaster độc lập.
            
- **TaskManagers (Workers - Nơi thực thi):**
    
    - Là các tiến trình JVM thực thi trực tiếp các tác vụ của dataflow, đồng thời lưu đệm (_buffer_) và trao đổi dữ liệu qua mạng (_network shuffle_) giữa các node.
        
    - Mỗi TaskManager chia tài nguyên của mình thành một hoặc nhiều **Task Slots** (ít nhất 1 slot).
        

### 2. Tasks, Operator Chains & Task Slots

![[Pasted image 20261213033011.png]]

- **Operator Chaining (Gộp chuỗi toán tử):**
    
    - Để tối ưu hiệu năng, Flink gộp các subtask nối tiếp nhau (ví dụ `source` $\rightarrow$ `map` $\rightarrow$ `filter`) thành một **Task** duy nhất và chạy trên **cùng một thread**.
        
    - Cách làm này giảm đáng kể chi phí chuyển giao dữ liệu giữa các thread (_thread handover_), giảm serialization và buffering, giúp tăng thông lượng (_throughput_) và giảm độ trễ (_latency_).
        
- **Task Slots & Cô lập tài nguyên:**
    
    - Mỗi TaskManager là một tiến trình JVM. Nếu TaskManager có $N$ slot, mỗi slot sẽ được dành riêng cố định $1/N$ lượng **Managed Memory** của JVM đó.
        
    - **Lưu ý quan trọng:** Task Slot **chỉ cô lập bộ nhớ RAM (Managed Memory), KHÔNG cô lập CPU**.
        
    - Các subtask nằm trong cùng một TaskManager sẽ dùng chung tiến trình JVM, ghép kênh kết nối TCP (_multiplexing_) và dùng chung gói tin heartbeat, giúp giảm chi phí quản lý trên từng task.

![[Pasted image 20261213033251.png]]


- **Slot Sharing (Chia sẻ Slot):**
    
    - Mặc định, Flink cho phép các subtask thuộc các operator khác nhau _trong cùng một job_ dùng chung một Task Slot (một slot có thể gánh trọn cả pipeline từ đầu đến cuối).
        
    - **Hai lợi ích lớn:**
        
        1. Tổng số slot cần thiết cho cả cụm chỉ cần bằng đúng **độ song song (parallelism) cao nhất** của job, không cần cộng dồn tổng số subtask.
            
        2. Tận dụng tối đa tài nguyên cụm: các tác vụ nhẹ (`map`) và tác vụ nặng (`window`) được dàn đều qua các TaskManager thay vì để tác vụ nhẹ chiếm dụng riêng một slot nhàn rỗi.

![[Pasted image 20261213033315.png]]

### 3. Các chế độ triển khai (Application vs. Session Cluster)

Một **Flink Application** là chương trình người dùng gọi một hoặc nhiều job từ hàm `main()`. Hiện tại Flink sử dụng 2 chế độ triển khai chính _(Job Cluster đã deprecated)_:

|**Tiêu chí**|**Flink Application Cluster (Khuyên dùng Production)**|**Flink Session Cluster**|
|---|---|---|
|**Vòng đời cụm (Lifecycle)**|Cụm chuyên biệt chỉ phục vụ **1 Flink Application duy nhất**. Hàm `main()` chạy trực tiếp trên JobManager thay vì trên Client. Khi ứng dụng kết thúc, cụm tự giải phóng.|Cụm chạy dài hạn (_long-running_), tiếp nhận nhiều application/job gửi lên liên tục. Khi job chạy xong, cụm vẫn giữ nguyên trạng thái chờ job mới.|
|**Cô lập tài nguyên & Lỗi**|**Tốt nhất:** ResourceManager và Dispatcher tách biệt hoàn toàn cho từng ứng dụng (rất phù hợp triển khai trên Kubernetes).|**Dùng chung:** Các job chia sẻ chung TaskManager. Nếu 1 TaskManager gặp sự cố, toàn bộ job có task trên node đó đều lỗi.|
|**Trường hợp sử dụng**|Các pipeline streaming chạy liên tục trên môi trường Production cần độ ổn định và cô lập cao.|Các truy vấn phân tích tương tác ngắn (_interactive queries_) cần chạy ngay lập tức mà không mất thời gian khởi tạo cụm mới.|