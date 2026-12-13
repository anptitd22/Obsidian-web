> TaskFlow API giúp định nghĩa task bằng decorator `@task` và thể hiện luồng dữ liệu bằng cách gọi hàm. Cú pháp này giảm boilerplate, nhưng cần hiểu một điểm quan trọng: khi DAG được parse, lời gọi decorated function tạo task/XComArg; nó không thực thi business logic ngay tại thời điểm đó.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Đọc TaskFlow bằng hai chiếc đồng hồ

- **Lúc Airflow đọc file DAG**: Python dựng bản thiết kế và các dependency. Thân hàm `@task` chưa xử lý dữ liệu.
    

- **Lúc một TaskInstance chạy**: task runtime mới thực thi thân hàm và tạo output.
    

Decorator là cú pháp `@...` đặt trên một hàm để Airflow biến hàm đó thành định nghĩa task. XComArg chưa phải dữ liệu thật; nó là “phiếu hẹn” trỏ tới output sẽ có trong tương lai.

Trong pipeline XómMart, gọi `extract()` trong phần định nghĩa DAG không tải đơn hàng ngay. Airflow chỉ ghi nhận rằng sẽ có một task tên `extract`. Đến khi DagRun thực sự chạy, worker mới thực thi phần code tải dữ liệu.

![[Pasted image 20261214004016.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ở Ảnh 1, bạn có thể thấy những hàm Python trong code đã trở thành các task nối với nhau trên Airflow như thế nào. Ảnh 2 tách rõ lúc DAG được đọc và lúc task thật sự chạy; Ảnh 3 là code đầy đủ.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Điều gì xảy ra khi gọi một decorated task?

![[Pasted image 20261214004037.png]]

Với một hàm Python thông thường, `result = extract()` trả về dữ liệu ngay trong cùng process.

Với hàm đã được decorate bằng `@task`, `result = extract()` tạo một task trong DAG và trả về XComArg - một tham chiếu đến output tương lai của task. Giá trị thật chỉ tồn tại khi TaskInstance chạy.

Vì thế, TaskFlow có hai thời điểm khác nhau:

- **Parse time**: Airflow xây cấu trúc DAG và dependency.
    

- **Run time**: task runtime thực thi thân hàm và lưu output theo XCom semantics.
    

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Đọc code TaskFlow trong ảnh

![[Pasted image 20261214004047.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3: DAG `daily_elt` với ba task `extract`, `load_raw` và `report`.

Logic của code:

- `extract()` trả về dictionary gồm đường dẫn file và số dòng nguồn.
    

- `multiple_outputs=True` cho phép truy cập từng key thông qua XComArg như `extracted["path"]`.
    

- `load_raw()` nhận đường dẫn, tạo dependency với `extract` và trả về số dòng đã nạp.
    

- `report()` nhận hai output; Airflow suy ra rằng task này phải chờ cả `extract` và `load_raw`.
    

- Không cần viết `>>` vì dependency đã được thể hiện qua luồng dữ liệu.
    

Nếu dependency chỉ thể hiện thứ tự mà không truyền output, dùng `task_a >> task_b` thường rõ nghĩa hơn việc tạo một giá trị giả để nối task.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) TaskFlow không làm biến mất Operator hay XCom

Decorated task vẫn được xây trên operator abstraction. Airflow vẫn tạo TaskInstance, quản lý retry, pool, queue, log và state như với Operator truyền thống.

TaskFlow cũng không loại bỏ XCom. Return value của task được truyền theo XCom semantics. Vì vậy:

- Trả metadata nhỏ như path, row count, partition hoặc object ID.
    

- Không trả DataFrame lớn hoặc toàn bộ dataset giữa các task.
    

- Không giả định hai task dùng chung RAM hoặc filesystem local.
    

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Khi nào dùng TaskFlow, khi nào dùng provider Operator?

Dùng TaskFlow khi:

- Logic điều phối hoặc Python nhẹ, dễ biểu diễn bằng input/output.
    

- Cần type hints và muốn tách pure function để unit test.
    

- Cần Dynamic Task Mapping từ output của upstream task.
    

Dùng provider Operator khi:

- Airflow đã có integration chuyên biệt cho SQL, cloud service, Kubernetes, Spark hoặc dbt.
    

- Cần templating, deferral, OpenLineage hoặc lifecycle behavior do provider triển khai.
    

- Muốn tránh tự viết lại authentication, polling và error handling.
    

Một DAG thực tế thường kết hợp cả TaskFlow tasks và provider Operators.

----------------------------------------

#### Kết luận

TaskFlow làm code DAG gần với Python dataflow hơn, nhưng decorated function call tạo task chứ không chạy hàm tại parse time. Hãy coi XComArg là tham chiếu tới output nhỏ và dùng provider integration cho hệ thống ngoài.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Bạn thích thể hiện dependency bằng luồng dữ liệu TaskFlow hay bằng toán tử `>>`?