_“Chạy task ở đâu?”_, _“chờ thế nào?”_, _“giữ state ở đâu?”_ và _“cảnh báo trễ ra sao?”_ là bốn câu hỏi hoàn toàn khác nhau. Nếu gộp tất cả chúng thành một lựa chọn executor duy nhất, hệ thống của bạn rất dễ đi vào ngõ cụt về mặt thiết kế.

----------------------------------------

####  **![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Tách bạch bốn trục trước khi chọn công nghệ**

- **Executor:** Chọn cơ chế đặt task vào môi trường chạy.
    

- **Deferral:** Giải phóng worker slot trong khoảng thời gian chờ đợi.
    

- **State Store:** Lưu trạng thái có vòng đời dài hơn biến cục bộ ở các scope được hỗ trợ.
    

- **Deadline Alert:** Phát thông báo khi thời hạn cam kết bị vượt quá.
    

_Câu chuyện ở XómMart:_ Một task có thể cần chạy trong pod riêng vì dùng thư viện đặc biệt, chờ job warehouse hoàn thành bằng cơ chế deferral, lưu lại external job ID để dùng xuyên suốt các vòng retry, và bắn cảnh báo nếu DagRun bị trễ 45 phút. Bốn nhu cầu này xuất hiện trong cùng một workflow, nhưng không thể giải quyết bằng cùng một nút cấu hình.

**Lưu ý qua ảnh minh họa bên dưới:**

![[Pasted image 20261214011832.png]]

- **Ảnh 1:** Nơi bạn lần theo một task cụ thể để xem nó được gửi qua executor nào và mang theo metadata gì trong lần chạy ấy.
    

![[Pasted image 20261214011840.png]]

- **Ảnh 2:** Sơ đồ tách bạch bốn quyết định kiến trúc thường bị trộn lẫn.
    

![[Pasted image 20261214011847.png]]

- **Ảnh 3:** Cấu hình multi-executor và code tham khảo.
    

----------------------------------------

####  **![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Nhiều executor trong cùng một deployment**

Airflow cho phép cấu hình một danh sách các executor (executor đứng đầu sẽ là mặc định). Từng Task hoặc DAG có thể chủ động chọn một executor đã được khai báo sẵn tùy theo đặc thù workload:

- **LocalExecutor:** Phù hợp với workload nhỏ hoặc chạy trên single-machine, nhưng phải chia sẻ tài nguyên trực tiếp với scheduler.
    

- **CeleryExecutor:** Sử dụng worker pool, rất hợp với bài toán cần throughput ổn định, nhưng đòi hỏi phải vận hành thêm broker/result backend và quản trị worker.
    

- **KubernetesExecutor:** Tạo pod riêng cho từng task, mang lại khả năng cô lập cực kỳ linh hoạt, nhưng đánh đổi bằng độ trễ khởi tạo và chi phí vận hành Kubernetes.
    

_Cập nhật quan trọng:_ Airflow 3 đã chính thức ngừng hỗ trợ `LocalKubernetesExecutor` và `CeleryKubernetesExecutor`. Thay vào đó, hãy dùng cơ chế **multi-executor** để thay thế cho mô hình hybrid cũ.

 ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) _Xem Ảnh 3 để tham khảo cấu hình multi-executor và cách gán executor cho từng task._

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Deferrable/Resumable không phải là executor

**Deferrable operator** chuyển phần thời gian chờ sang cho component Triggerer gánh, giúp giải phóng worker slot cho việc khác. **Async/resumable tasks** mở rộng thêm mô hình tạm dừng và tiếp tục.

Tuy nhiên, cả hai cơ chế này đều yêu cầu code/provider phải hỗ trợ và Triggerer phải có đủ capacity. Chúng giúp tối ưu tài nguyên chờ, chứ không biến một tác vụ compute nặng thành nhẹ được.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Task/Asset State Store mới trong Airflow 3.3

State Store sinh ra để lưu trữ trạng thái có vòng đời dài hơn biến cục bộ:

- **Task state:** Gắn liền với `TaskInstance` và có thể sống sót qua các lần retry hoặc crash.
    

- **Asset state:** Gắn liền với Asset và có thể được đọc xuyên suốt qua nhiều lần chạy.
    

 ![🚨](https://static.xx.fbcdn.net/images/emoji.php/v9/t45/1/16/1f6a8.png) **Lưu ý giới hạn:** State Store không dùng để thay thế XCom cho việc truyền output thông thường giữa các task, không thay thế Variable cho cấu hình deployment, và tuyệt đối không phải nơi chứa dataset dung lượng lớn. Khi sử dụng, bắt buộc phải thiết lập chính sách retention, cleanup và security rõ ràng.

----------------------------------------

####  ![4️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/td7/1/16/34_20e3.png) Deadline Alerts thay thế hướng SLA cũ

Cơ chế SLA của Airflow 2 đã bị loại bỏ hoàn toàn. **Deadline Alerts** xuất hiện từ bản 3.1 và hiện vẫn đang ở trạng thái _experimental_ trong bản 3.3. Bạn có thể đặt deadline tính từ thời điểm DagRun được đưa vào hàng đợi và gọi Notifier khi quá hạn. Tuy nhiên, nếu đây là cam kết kinh doanh sống còn, bạn vẫn cần có hệ thống monitoring dự phòng độc lập.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) **Trong hệ thống của bạn, workload nào đang cần pod isolation và workload nào ưu tiên worker latency thấp? Comment bên dưới cho mình biết với nhé!**