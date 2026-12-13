> 	Hiểu đúng DAG giúp bạn đọc Graph View, thiết kế dependency và chẩn đoán lỗi chính xác hơn. Đây cũng là nơi người mới thường đánh đồng **_định nghĩa workflow_** với **_một lần workflow chạy_**.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) DAG thực sự là gì?

![[Pasted image 20261214003323.png]]

DAG là viết tắt của Directed Acyclic Graph - đồ thị có hướng, không chu trình:

- **Directed**: mỗi cạnh có chiều. Nếu A → B, B là downstream của A.
    

- **Acyclic**: không tồn tại đường đi từ một node rồi quay lại chính node đó.
    

- **Graph**: tập các node và các cạnh mô tả quan hệ giữa chúng.
    

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Trong Airflow, DAG mô tả cấu trúc và quy tắc của workflow. DAG không phải là dữ liệu, không phải một tiến trình luôn chạy và cũng không phải một lần thực thi cụ thể.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Một lần DAG được kích hoạt tạo ra một DagRun. Với mỗi task trong DagRun đó, Airflow tạo một TaskInstance để theo dõi trạng thái thực thi như `scheduled`, `queued`, `running`, `success` hoặc `failed`.

----------------------------------------

####  **![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Phân biệt bốn khái niệm thường bị nhầm**

- **DAG**: định nghĩa workflow, lịch và dependency.
    

- **Operator**: template mô tả một loại công việc, ví dụ chạy SQL, Bash hoặc gọi dịch vụ ngoài.
    

- **Task**: một Operator đã được cấu hình và gắn vào DAG; decorated task từ TaskFlow cũng tạo task trên operator abstraction.
    

- **TaskInstance**: một task cụ thể trong một DagRun cụ thể, có trạng thái và log riêng.
    

> **Cách nhớ ngắn gọn**: DAG là bản thiết kế; DagRun là một lần triển khai bản thiết kế; Task là một bước trong bản thiết kế; TaskInstance là lần chạy thực tế của bước đó.

----------------------------------------

####  **![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Fan-out và fan-in trong một DAG**

![[Pasted image 20261214003341.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 2: code tạo đồ thị `extract → load_raw → [dim_customer, dim_product] → marts`.

**Logic của code:**

- `extract` và `load_raw` tạo chuỗi dependency tuyến tính.
    

- Sau `load_raw`, hai task dimension có thể chạy song song nếu còn đủ slot và các dependency khác đều thỏa.
    

- `marts` là điểm fan-in; theo trigger rule mặc định, nó chỉ đủ điều kiện chạy khi cả hai upstream đều thành công.
    

- `EmptyOperator` không xử lý dữ liệu. Nó được dùng ở đây để tập trung minh họa topology của đồ thị.
    

> Toán tử `>>` và `<<` chỉ biểu diễn dependency; chúng không có nghĩa là các hàm Python đang được gọi tuần tự trong cùng một process.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Vì sao DAG không được có chu trình?

Nếu A chờ B nhưng B lại chờ A, không task nào có thể đủ điều kiện chạy. Airflow kiểm tra cycle khi parse DAG và từ chối đồ thị có vòng lặp.

Nếu business process thực sự lặp, hãy biểu diễn vòng lặp bằng một trong các cách phù hợp hơn:

- Dynamic Task Mapping cho tập đầu vào được xác định ở runtime.
    

- Nhiều DagRun theo schedule hoặc event.
    

- Một task thực thi thuật toán lặp có giới hạn bên trong chính task đó.
    

Không nên tạo dependency vòng để mô phỏng vòng lặp nghiệp vụ.

----------------------------------------

#### Kết luận

DAG là mô hình dependency, không phải một lần chạy. Operator mô tả loại công việc; Task là node đã cấu hình; TaskInstance là lần thực thi có trạng thái. Phân biệt đúng bốn lớp này là nền tảng để hiểu Scheduler, Executor và UI của Airflow.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Nếu nhìn vào một pipeline hiện tại, bạn có thể xác định đâu là DAG, DagRun, Task và TaskInstance không?