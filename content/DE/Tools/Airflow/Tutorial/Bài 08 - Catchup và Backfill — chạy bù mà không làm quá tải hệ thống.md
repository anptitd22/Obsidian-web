
“Chạy lại 30 ngày dữ liệu” nghe giống một vòng lặp đơn giản. Trong thực tế, mỗi ngày là một kỳ dữ liệu có state, retry, giới hạn concurrency và nguy cơ ghi trùng. Airflow tách hai cơ chế: catchup tự động và backfill có chủ đích.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Phân biệt

![[Pasted image 20261214004709.png]]

- **Catchup**: Scheduler tự tạo những lần chạy theo lịch còn thiếu.
    

- **Backfill**: người vận hành chủ động yêu cầu chạy lại một khoảng lịch sử với chính sách rõ ràng.
    

Cả hai đều có thể tạo nhiều DagRun. Vì vậy pipeline phải ghi dữ liệu an toàn khi chạy lại và phải có giới hạn tải.

Nếu XómMart sửa công thức tính doanh thu và cần dựng lại 30 ngày, đó là một backfill có chủ đích. Nếu một DAG mới được bật với `start_date` từ đầu tháng và Scheduler tự tạo các interval còn thiếu, đó là catchup. Kết quả có thể cùng là nhiều DagRun, nhưng người khởi tạo và cách kiểm soát khác nhau.

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 là form bạn sẽ dùng để khai báo một đợt backfill trong Airflow 3. Trước khi bấm chạy, hãy nhìn kỹ khoảng ngày và giới hạn số run đồng thời. Ảnh 2 minh họa phạm vi xử lý; Ảnh 3 chứa cấu hình DAG và lệnh CLI.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Catchup là gì?

Với DAG chạy theo thời gian, `catchup=True` cho phép Scheduler tạo các DagRun cho những data interval đã hoàn tất nhưng chưa được chạy kể từ `start_date`.

> Ví dụ, một DAG chạy hằng ngày có `start_date` từ nhiều tháng trước có thể tạo hàng trăm run khi được bật lần đầu. Điều đó có thể đúng với nhu cầu xử lý lịch sử, nhưng cũng có thể dồn tải lớn lên warehouse và các API bên ngoài.

`catchup=False` chỉ ngăn việc tự động tạo các interval quá khứ theo cơ chế catchup. Nó không vô hiệu hóa manual run, backfill hoặc mọi hình thức chạy lại.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Backfill khác catchup như thế nào?

![[Pasted image 20261214004718.png]]

Backfill là một operation được tạo có chủ đích cho một khoảng logical dates. Trong Airflow 3, có thể tạo backfill từ UI, CLI hoặc REST API và cấu hình:

- Khoảng `from`/`to` cần xem xét.
    

- `reprocess-behavior`: cách xử lý khi run đã tồn tại, ví dụ chỉ tạo lại run failed.
    

- `max-active-runs`: giới hạn số backfill runs chạy đồng thời.
    

- Thứ tự chạy xuôi hoặc ngược thời gian.
    

- Dry run để xem những logical dates sẽ được xem xét trước khi tạo run.
    

Backfill có concurrency riêng với giới hạn active runs của DAG, nên phải đánh giá cả hai lớp cùng pool và capacity của hệ đích.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) code MẪU

![[Pasted image 20261214004727.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3.

Phần DAG:

- `start_date` là mốc tĩnh, có timezone.
    

- `catchup=False` giữ cho việc chạy bù không xảy ra tự động khi bật DAG.
    

- Mỗi DagRun vẫn phải xử lý đúng một data interval.
    

Phần CLI:

- Tạo backfill từ 21/06 đến 20/07 cho DAG `daily_elt`.
    

- `failed` chỉ reprocess theo behavior tương ứng với run đã thất bại.
    

- `max-active-runs 3` giới hạn số run của backfill operation hoạt động đồng thời.
    

Trước khi chạy lệnh thật, nên dùng dry run, ước tính số partition, chi phí warehouse và quota của source/target.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Checklist an toàn trước khi backfill

- Task có idempotent và atomic không?
    

- Dữ liệu nguồn cũ còn tồn tại và có schema tương thích không?
    

- Retry có thể tạo duplicate hoặc side effect lặp không?
    

- Pool, DAG concurrency và backfill concurrency đã giới hạn chưa?
    

- Alert có phân biệt failure của backfill với production run không?
    

- Downstream consumer có chịu được nhiều partition cập nhật đồng thời không?
    

- Có kế hoạch kiểm tra row count, checksum hoặc business metrics sau backfill không?
    

Backfill là một data operation có rủi ro, không chỉ là thao tác scheduler.

----------------------------------------

#### Kết luận

Catchup tự động hoàn thiện các interval bị bỏ lỡ theo timetable. Backfill cho phép chọn phạm vi và chính sách reprocessing có kiểm soát. Cả hai chỉ an toàn khi task được thiết kế idempotent và capacity được giới hạn rõ ràng.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Lần backfill lớn nhất của bạn kéo dài bao nhiêu ngày, và bottleneck nằm ở Airflow hay warehouse?