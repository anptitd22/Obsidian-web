Airflow không phải một thư viện chỉ cần _pip install_ rồi chạy một file Python. Một deployment đầy đủ có Scheduler, DAG Processor, API Server, metadata database và ít nhất một execution environment.

Để học và phát triển local, Astro CLI là một lựa chọn thuận tiện vì nó đóng gói các component vào môi trường containerized và giữ cấu hình theo project.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Ba khái niệm trước khi mở terminal

- **Local environment**: môi trường Airflow chạy trên máy cá nhân để học và kiểm thử.
    

- **Container**: gói runtime và dependency để mọi thành viên chạy gần giống nhau.
    

- **Astro CLI**: công cụ của Astronomer hỗ trợ tạo và chạy project Airflow local; đây không phải thành phần bắt buộc của Apache Airflow.
    

> Một tình huống quen thuộc ở XómMart: DAG chạy trên máy của người viết nhưng đồng đội clone repository lại gặp lỗi thiếu provider. Khi runtime và dependency được khai báo trong project, cả hai người có thể tái hiện cùng môi trường trước khi mở pull request.

![[Pasted image 20261214003839.png]]

 ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 cho bạn xem nơi Airflow hiển thị chính file DAG đang được chạy. Ảnh 2 mô tả vòng lặp quen thuộc của người làm dữ liệu: sửa code → parse → chạy → xem log. Ảnh 3 chứa các lệnh có thể sao chép.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Local environment cần giải quyết điều gì?

![[Pasted image 20261214003853.png]]

Một môi trường phát triển tốt cần:

- Pin phiên bản Airflow, providers và Python dependencies.
    

- Có metadata database tách khỏi máy cá nhân.
    

- Khởi động các component bằng lệnh lặp lại được.
    

- Cho phép parse DAG, xem UI và đọc task log.
    

- Có cấu trúc thư mục gần với pipeline thật.
    

Astro CLI hỗ trợ các nhu cầu này, nhưng production-like không có nghĩa là tương đương production. Local environment không mô phỏng đầy đủ high availability, network policy, autoscaling, secrets backend, backup hay disaster recovery.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Ba lệnh cơ bản

![[Pasted image 20261214003910.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần Terminal.

- `astro dev init`: tạo cấu trúc project ban đầu.
    

- `astro dev start`: build image và khởi động Airflow local bằng container.
    

- `astro dev parse`: kiểm tra DAG import/parse trong environment của project.
    

URL, port và thông tin đăng nhập có thể thay đổi theo phiên bản Astro CLI hoặc cấu hình project. Hãy dùng giá trị CLI in ra thay vì ghi nhớ một port cố định.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Cấu trúc project nên hiểu như thế nào?

 ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần Cấu trúc project.

- `dags/`: DAG definitions và module Python phục vụ DAG authoring.
    

- `include/`: SQL, template hoặc file hỗ trợ cần được đóng gói cùng project.
    

- `requirements.txt`: providers và Python packages bổ sung; nên pin phiên bản có chủ đích.
    

- `Dockerfile`: xác định Runtime image và các dependency cấp hệ điều hành.
    

- `airflow_settings.yaml`: seed Connections, Variables hoặc Pools cho local; không commit secret thật.
    

Top-level code trong DAG file được chạy khi parse. Vì vậy, tránh gọi API, query database hoặc đọc lượng dữ liệu lớn ở cấp module; các thao tác đó làm chậm DAG Processor và có thể khiến DAG biến mất khỏi UI khi external system lỗi.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) DAG đầu tiên đang làm gì?

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần `dags/hello_elt.py`.

Logic của code:

- `DAG` được import từ public API `airflow.sdk` của Airflow 3.
    

- `start_date` là một mốc tĩnh và có timezone; không dùng `datetime.now()` vì kết quả parse sẽ thay đổi theo thời gian.
    

- `schedule="@daily"` tạo DagRun theo timetable hằng ngày.
    

- `catchup=False` ngăn Scheduler tự tạo toàn bộ các interval quá khứ kể từ `start_date` khi DAG được bật.
    

- `BashOperator` đến từ standard provider và tạo task `say_hi`.
    

- `{{ ds }}` được render ở runtime từ logical date của DagRun, không phải ngày hiện tại của máy.
    

Ví dụ này chỉ kiểm tra đường đi từ DAG file đến task log. Một DAG production còn cần retry phù hợp, execution timeout, owner, alert, idempotency, tests và runbook.

----------------------------------------

#### Kết luận

Mục tiêu của local environment không chỉ là mở được UI, mà là tái tạo được dependency và hành vi parse bằng một cấu hình có thể version-control. Hãy pin Runtime/providers và chạy parse test trước khi đưa DAG vào CI/CD.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Bạn đang phát triển Airflow bằng Astro CLI, Docker Compose hay một môi trường managed?