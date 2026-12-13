Khi một task không chạy, câu “Scheduler bị lỗi” thường xuất hiện rất nhanh. Nhưng Airflow 3 là một hệ thống gồm nhiều component với trách nhiệm khác nhau. Muốn debug đúng, chúng ta cần biết task đang dừng ở lớp nào.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Hãy hình dung Airflow như một nhà hàng

- DAG Processor đọc công thức và kiểm tra cấu trúc.
    

- Scheduler nhìn đơn hàng và quyết định món nào đã đủ điều kiện bắt đầu.
    

- Executor chọn cách chuyển việc tới bếp.
    

- Worker, process hoặc pod là nơi món ăn thực sự được làm.
    

- Metadata Database là sổ trạng thái; API Server phục vụ UI và API.
    

Phép so sánh này chỉ để định vị trách nhiệm. Trong Airflow, các component trao đổi trạng thái theo kiến trúc cụ thể của deployment.

Ví dụ, file đơn hàng XómMart đã tới nhưng task vẫn nằm ở trạng thái `queued`. Scheduler có thể đã hoàn thành phần quyết định; điểm nghẽn lúc này có thể nằm ở Executor, worker capacity, pool hoặc queue. Gọi chung là “Scheduler lỗi” sẽ khiến đội ngũ kiểm tra sai chỗ.

![[Pasted image 20261214003447.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 là trang Home mà người trực vận hành sẽ mở khi muốn biết “Airflow có đang khỏe không?”. Bạn sẽ thấy tình trạng của Scheduler, Triggerer, DAG Processor và Metadata Database. Ảnh 2 nối các thành phần thành một luồng dễ theo dõi; Ảnh 3 là các lệnh kiểm tra deployment.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Các component chính của Airflow 3

![[Pasted image 20261214003510.png]]

- **DAG Processor:** đọc DAG bundle, thực thi code định nghĩa DAG trong môi trường parse và tạo serialized DAG cho Scheduler sử dụng.
    

- **Scheduler:** tạo DagRun theo timetable hoặc event, đánh giá dependency và xác định TaskInstance nào sẵn sàng.
    

- **Executor:** cơ chế nằm trong Scheduler, nhận task đã sẵn sàng và quyết định cách submit workload đến execution environment.
    

- **Task runtime:** process, worker hoặc pod nơi code của task thực sự chạy.
    

- **API Server:** phục vụ UI, public REST API và Task Execution API. Trong Airflow 3, task runtime trao đổi với control plane qua API thay vì truy cập trực tiếp metadata database.
    

- **Metadata Database:** lưu trạng thái cốt lõi của DAG, DagRun, TaskInstance và các metadata vận hành khác.
    

- **Triggerer:** component tùy chọn nhưng cần thiết khi dùng deferrable operators; nó chạy các Trigger bất đồng bộ trong thời gian task chờ.
    

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Scheduler và Executor không phải là một khái niệm

- **Scheduler trả lời:** “TaskInstance nào đã đủ điều kiện chạy?”.
    

- **Executor trả lời:** “Task đó sẽ được submit theo cơ chế nào?”.
    

Ví dụ:

- LocalExecutor tạo task process trên máy chạy Scheduler.
    

- CeleryExecutor gửi task đến hàng đợi để Celery worker nhận.
    

- KubernetesExecutor tạo một Kubernetes Pod cho từng task.
    

Executor không quyết định dependency nghiệp vụ và cũng không thay thế Scheduler. Worker hoặc Pod là execution environment, không phải Executor.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Vòng đời rút gọn của một task

- DAG Processor parse và serialize DAG.
    

- Scheduler tạo DagRun khi timetable hoặc asset event thỏa điều kiện.
    

- Scheduler đánh giá upstream dependency, trigger rule, pool và các giới hạn concurrency.
    

- TaskInstance chuyển sang trạng thái phù hợp để được queue.
    

- Executor submit task đến task runtime.
    

- Task runtime thực thi code, ghi log và giao tiếp với API Server.
    

- Trạng thái cuối cùng được cập nhật; Scheduler tiếp tục đánh giá downstream tasks.
    

Vì vậy, task không chạy có thể do nhiều nguyên nhân: DAG parse lỗi, chưa có DagRun, dependency chưa thỏa, pool hết slot, executor không submit được, worker thiếu dependency hoặc dịch vụ ngoài gặp lỗi.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Scale đúng component theo bottleneck

Không có một công thức thêm worker là nhanh hơn cho mọi hệ thống:

- **DAG parse chậm**: kiểm tra import nặng, top-level I/O và năng lực DAG Processor.
    

- **Scheduling chậm**: kiểm tra metadata database, số lượng active task và cấu hình Scheduler.
    

- **Queue dài nhưng Scheduler khỏe**: kiểm tra worker capacity, executor, pool và queue routing.
    

- **Nhiều task chờ I/O**: cân nhắc reschedule sensor hoặc deferrable operator cùng Triggerer.
    

- **UI/API chậm**: kiểm tra API Server và truy vấn metadata.
    

Khả năng mở rộng đến từ việc đo đúng bottleneck, không phải chọn component mạnh nhất theo cảm tính.

----------------------------------------

#### Kết luận

Scheduler quyết định task nào sẵn sàng; Executor quyết định cách submit; task runtime mới là nơi code chạy. DAG Processor, API Server, metadata database và Triggerer hoàn thiện control plane của Airflow 3.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Khi task bị kẹt ở trạng thái `queued`, bạn sẽ kiểm tra component nào trước?

![[Pasted image 20261214003542.png]]