Một pipeline không phải lúc nào cũng chạy mọi nhánh. Có ngày không có dữ liệu, có khách hàng cần full load, có khách hàng chỉ cần incremental load. Airflow biểu diễn các quyết định đó bằng state và dependency - không phải bằng cách giấu toàn bộ workflow trong một khối `if/else` Python.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Ví dụ dễ hình dung

Sau task kiểm tra dữ liệu, workflow chọn một trong hai đường: nạp tăng dần hoặc nạp toàn bộ. Đường không được chọn mang trạng thái `skipped`, nghĩa là “chủ ý không chạy”, không phải lỗi.

Trigger rule là điều kiện để task hội tụ phía sau quyết định có chạy hay không dựa trên trạng thái upstream.  

Ví dụ, XómMart chọn `load_incremental` vào ngày thường và `load_full` khi người vận hành yêu cầu rebuild. Nhánh còn lại bị skip là đúng. Task `publish` chỉ nên chạy khi một nhánh thành công và không nhánh nào thất bại; nó không nên chạy bằng mọi giá chỉ vì được đặt `all_done`.

![[Pasted image 20261214010548.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 cho thấy một lần chạy sau khi Airflow đã chọn nhánh: task nào chạy, task nào được skip và các nhánh gặp lại ở đâu. Ảnh 2 lược thành sơ đồ quyết định; Ảnh 3 là code branching hoàn chỉnh.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Branching thực sự làm gì?

![[Pasted image 20261214010627.png]]

Task dùng `@task.branch` trả về `task_id` của một hoặc nhiều task ngay downstream. Nhánh được chọn tiếp tục; các nhánh còn lại chuyển sang `skipped`. Trả về `None` nghĩa là bỏ qua toàn bộ downstream trực tiếp.

`skipped` không phải `failed`. Đây là một kết quả điều khiển hợp lệ, nhưng nó ảnh hưởng tới task hội tụ phía sau.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Vì sao task join thường bị skip ngoài ý muốn?

Trigger rule mặc định là `all_success`. Sau branching, ít nhất một upstream thường ở trạng thái `skipped`, nên task join dùng mặc định cũng bị skip.

![[Pasted image 20261214010639.png]]

>  ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) Xem Ảnh 3 để đọc code hoàn chỉnh.

Logic:

- `choose_path` chọn full load hoặc incremental load.
    

- Nhánh không được chọn chuyển sang `skipped`.
    

- `publish` dùng `none_failed_min_one_success`: không upstream nào fail và có ít nhất một upstream thành công.
    

- Dependency được khai báo tường minh để graph trên UI phản ánh đúng workflow.
    

Không dùng `all_done` một cách máy móc cho join: rule đó vẫn cho task chạy khi upstream fail, có thể vô tình publish dữ liệu chưa hoàn chỉnh.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) `fail_fast=True` không thay thế trigger rule

`fail_fast=True` yêu cầu DagRun dừng nhanh khi một task fail: task đang chạy bị đánh dấu failed và task chưa chạy bị skipped. Trong DAG fail-fast, task phải dùng trigger rule `all_success`.

Đây là chính sách cho workflow cần dừng toàn bộ ngay khi có lỗi; không phù hợp với DAG có cleanup, nhánh độc lập hoặc logic hội tụ cần trigger rule khác.

----------------------------------------

#### Checklist thiết kế control flow

- Branch function chỉ quyết định đường đi, không làm compute nặng.
    

- Mọi `task_id` trả về phải tồn tại và nằm trực tiếp downstream.
    

- Chọn trigger rule theo điều kiện nghiệp vụ, không theo mục tiêu “làm task chạy bằng được”.
    

- Test ít nhất từng nhánh, trường hợp không chọn nhánh và trường hợp upstream fail.
    

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Pipeline của bạn có task join nào đang dùng `all_done` chỉ để tránh bị skip không?