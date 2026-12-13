Hai task Airflow có thể chạy ở hai process, worker hoặc pod khác nhau. Vì vậy, biến Python trong RAM không phải là cơ chế giao tiếp giữa task. Airflow cung cấp XCom để lưu và truy xuất các giá trị gắn với task execution.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) XCom là phiếu gửi đồ, không phải xe tải

Nếu task A tạo một file lớn, task B không cần nhận toàn bộ file qua Airflow. Task A nên lưu file ở object storage hoặc bảng dữ liệu rồi gửi cho task B một thông tin nhỏ như URI, table name hoặc partition key.

**Thông tin nhỏ đó phù hợp với XCom. Dataset lớn thì không.**

Ví dụ, task ingest của XómMart ghi 12 GB đơn hàng vào `s3://xommart/orders/dt=2026-07-20/`. Task sau chỉ cần nhận URI này và row count. Đẩy cả DataFrame 12 GB qua XCom vừa chậm vừa đặt sai gánh nặng lên hạ tầng metadata.

![[Pasted image 20261214004336.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 mở đúng nơi bạn sẽ kiểm tra một giá trị XCom khi debug. Hãy để ý rằng đây là metadata nhỏ phục vụ điều phối, không phải chỗ chứa cả dataset. Ảnh 2 minh họa hai cách truyền dữ liệu; Ảnh 3 đặt pattern nên dùng cạnh anti-pattern cần tránh.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) XCom là gì?

![[Pasted image 20261214004349.png]]

XCom, viết tắt của cross-communication, là cơ chế trao đổi giá trị giữa các task. Với TaskFlow, return value của decorated task thường được đẩy vào XCom tự động và downstream task nhận giá trị thông qua XComArg.

Với default XCom backend, payload được serialize và lưu trong metadata database. Vì metadata DB còn phục vụ scheduling và UI, payload lớn hoặc số lượng XCom quá nhiều có thể làm tăng chi phí lưu trữ, truy vấn và cleanup.

Không có một giới hạn vài KB đúng cho mọi backend và deployment. Quy tắc an toàn hơn là: XCom nên mang dữ liệu điều khiển nhỏ, không mang dataset nghiệp vụ lớn.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Pattern nên dùng: lưu dữ liệu ngoài, truyền reference

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần Nên dùng.

![[Pasted image 20261214004359.png]]

Logic của code:

- `extract()` tạo đường dẫn partition từ `{{ ds }}`.
    

- Dataset được ghi vào object storage.
    

- Task chỉ return đường dẫn; XCom chứa một chuỗi nhỏ.
    

- `load()` nhận đường dẫn và yêu cầu warehouse nạp dữ liệu từ vị trí đó.
    

Các hàm `fetch_orders`, `write_parquet` và `copy_into_warehouse` là adapter minh họa đã được rút gọn; trong code thật, hãy triển khai chúng bằng provider Hook/Operator hoặc client library có timeout, authentication và error handling rõ ràng.

Reference có thể là object URI, table name, partition key, job ID hoặc một tập metrics nhỏ. Hệ lưu trữ ngoài phải có lifecycle, access control và schema rõ ràng; XCom không tự giải quyết các trách nhiệm đó.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Anti-pattern: trả DataFrame lớn

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần “Không nên dùng với default XCom backend”.

Khi task trả một DataFrame lớn, Airflow phải serialize payload, chuyển qua execution boundary và ghi vào XCom backend. Với default backend, metadata DB chịu tải không phù hợp với vai trò của nó.

Object Storage XCom Backend có thể offload payload vượt ngưỡng sang S3, GCS hoặc storage tương thích và chỉ giữ reference trong metadata DB. Đây là lựa chọn hữu ích cho một số object trung gian, nhưng không biến XCom thành hệ thống quản lý bulk data. Dataset lớn vẫn cần định dạng, partitioning, retention và quyền truy cập độc lập.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Những điều XCom không nên chứa

- Password, token hoặc secret; hãy dùng Connection và secrets backend.
    

- Dataset lớn hoặc hàng triệu records.
    

- Trạng thái business cần tồn tại lâu dài và được audit độc lập.
    

- Object phụ thuộc vào filesystem local của một worker.
    

Ngoài kích thước, hãy quan tâm số lượng XCom, thời gian lưu giữ, cleanup policy và chi phí deserialize khi mở UI hoặc chạy downstream tasks.

----------------------------------------

#### Kết luận

XCom là kênh metadata giữa task. Với default backend, payload nằm trong metadata DB; với object-storage backend, payload có thể được offload nhưng reference vẫn được quản lý qua Airflow. Thiết kế bền vững là lưu dữ liệu thật ở hệ chuyên dụng và truyền reference nhỏ qua XCom.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) XCom lớn nhất bạn từng gặp chứa path, JSON hay cả DataFrame?