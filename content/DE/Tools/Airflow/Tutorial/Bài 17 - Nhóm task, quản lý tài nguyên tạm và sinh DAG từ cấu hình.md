Khi DAG lớn dần, ba bài toán thường bị trộn lẫn: nhóm task cho dễ đọc, quản lý vòng đời tài nguyên và sinh cấu trúc DAG từ cấu hình. Airflow có ba cơ chế khác nhau cho ba mục đích này.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Ba câu hỏi, ba cơ chế

- Muốn graph gọn hơn? Dùng TaskGroup.
    

- Muốn tạo và thu hồi tài nguyên đúng vòng đời? Dùng setup/teardown.
    

- Muốn sinh nhiều DAG có cấu trúc ổn định từ config lúc parse? Dùng Dynamic DAG Generation.
    

Dynamic Task Mapping là khái niệm khác: nó mở rộng số task khi workflow đang chạy.  

Ở XómMart, TaskGroup có thể gom các model staging cho graph dễ đọc. Setup tạo một schema tạm trước khi build; teardown xóa schema sau khi xong. Còn danh sách domain cố định như sales, finance và inventory có thể sinh DAG từ config lúc parse. Ba nhu cầu nhìn giống nhau trên graph nhưng có vòng đời khác nhau.

![[Pasted image 20261214010727.png]]

![[Pasted image 20261214010812.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 cho thấy cấu trúc task mà người vận hành thực sự nhìn thấy khi mở DAG. Hãy nhớ: một nhóm trông gọn trên graph chưa chắc đã quản lý vòng đời tài nguyên. Ảnh 2 phân vai các khái niệm; Ảnh 3 ghép TaskGroup với setup/teardown.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) TaskGroup chỉ nhóm giao diện và namespace

TaskGroup giúp thu gọn graph và tạo `group_id.task_id`. Nó không phải SubDAG, không tạo scheduler riêng và không phải ranh giới thực thi. Trong Airflow 3, SubDAG đã bị loại bỏ; hãy dùng TaskGroup để tổ chức graph.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Setup/teardown mô hình hóa vòng đời tài nguyên

![[Pasted image 20261214010821.png]]

>  ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) Xem Ảnh 3 để đọc code hoàn chỉnh.

Logic:

- `create_workspace` được đánh dấu setup.
    

- Task trong `TaskGroup` dùng workspace để ingest và validate.
    

- `delete_workspace` là teardown gắn với setup nên vẫn được xét chạy sau phần work, kể cả khi work fail.
    

- Nếu cleanup fail phải làm cả DagRun fail, bật `on_failure_fail_dagrun=True`; mặc định teardown không quyết định trạng thái DagRun.
    

Teardown không phải nơi che lỗi. Cleanup cần idempotent vì chính nó cũng có thể retry.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Dynamic DAG Generation khác Dynamic Task Mapping

- **Dynamic DAG Generation**: cấu trúc được tạo lúc parse; số task ổn định giữa các DagRun.
    

- **Dynamic Task Mapping**: số task instance được mở rộng lúc runtime từ dữ liệu upstream.
    

Khi sinh DAG/task từ cấu hình, luôn dùng thứ tự ổn định như `sorted()`. Không query Airflow Variable hoặc database ở top-level: việc đó làm tăng parse latency và tải metadata DB. Dùng environment variable hoặc code/config được tạo sẵn trong deployment.

----------------------------------------

#### Quy tắc chọn cơ chế

- Muốn graph dễ đọc → TaskGroup.
    

- Muốn quản lý create/use/delete tài nguyên → setup/teardown.
    

- Muốn sinh nhiều DAG có cấu trúc ổn định → Dynamic DAG Generation.
    

- Muốn fan-out theo kết quả runtime → Dynamic Task Mapping.
    

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) DAG của bạn đang dùng TaskGroup để nhóm logic hay đang vô tình coi nó như một execution boundary?