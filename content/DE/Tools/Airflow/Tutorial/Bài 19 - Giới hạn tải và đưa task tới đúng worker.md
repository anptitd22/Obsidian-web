Executor có thể chạy 500 task không có nghĩa là data warehouse của bạn chịu được 500 query cùng lúc. Airflow cần nhiều lớp giới hạn, bởi mỗi lớp được sinh ra để bảo vệ một tài nguyên khác nhau trong hệ thống.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Giới hạn khác định tuyến như thế nào?

**Pool** và **Concurrency** trả lời cho câu hỏi: _"Được chạy đồng thời bao nhiêu?"_. **Queue** trả lời: _"Worker nhóm nào sẽ nhận task?"_. **Priority** trả lời: _"Task nào được ưu tiên xét trước khi nhiều task cùng tranh chỗ?"_.

> **Cần lưu ý:** Không có cơ chế nào trong số này tự tạo thêm CPU hay quota cho warehouse.

Hãy tưởng tượng warehouse **XómMart** của chúng ta hoạt động ổn định nhất ở mức tải 8 query nặng. Việc Airflow có 50 worker cũng không thể biến con số 8 đó thành 50. Ở đây, pool `warehouse_heavy` sẽ làm nhiệm vụ giữ mức tải nằm trong ngân sách cho phép, còn queue `analytics` chỉ đơn thuần đưa task tới đúng nhóm worker xử lý. Việc nhầm lẫn giữa hai khái niệm này có thể khiến cả Airflow lẫn warehouse trông có vẻ rảnh rỗi, nhưng thực tế task lại không được chạy đúng nơi cần thiết.

**Lưu ý qua ảnh minh họa bên dưới:**

![[Pasted image 20261214011022.png]]

- **Ảnh 1:** Khi một task nằm chờ quá lâu, đây là nơi bạn kiểm tra xem nó đang dùng pool và executor nào. Hai trường nhỏ này thường giải thích lý do vì sao còn worker nhưng task vẫn chưa chạy.
    

![[Pasted image 20261214011046.png]]

- **Ảnh 2:** Bản đồ capacity của hệ thống.
    

![[Pasted image 20261214011053.png]]

- **Ảnh 3:** Cách gán pool, queue và priority (Code hoàn chỉnh).
    

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Bản đồ các lớp kiểm soát

- **`parallelism`****:** Trần số lượng task đang chạy trên toàn bộ hệ thống Airflow cho mỗi scheduler.
    

- **`max_active_runs`****:** Trần số lượng DagRun chạy đồng thời của một DAG.
    

- **`max_active_tasks`****:** Trần số lượng task instance chạy đồng thời của một DAG tính trên mọi active runs.
    

- **Pools:** Ngân sách slot dành cho các tài nguyên dùng chung (như data warehouse hoặc API).
    

- **`pool_slots`****:** Task nặng có thể khai báo tiêu thụ nhiều hơn 1 slot.
    

- **Queue:** Route task tới đúng nhóm worker phù hợp (đặc biệt quan trọng với CeleryExecutor). Queue hoàn toàn không phải là concurrency limit.
    

- **`priority_weight`****:** Thứ tự ưu tiên khi các runnable task cùng tranh giành capacity. Trọng số này không tạo thêm capacity và cũng không preempt (chiếm quyền) của task đang chạy.
    

> _Ví dụ thực tế (Xem Ảnh 3):_ Đặt một query nặng vào `warehouse_heavy`, cấu hình sử dụng 2 slots và tăng priority cho tác vụ publish quan trọng.

> **Lưu ý:** Pool phải được tạo trước trong UI/CLI/API. Nếu chỉ định queue, bắt buộc phải có worker đang consume queue đó.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Những nhầm lẫn nguy hiểm cần tránh

- **Tăng worker nhưng không giới hạn downstream:** Chỉ làm warehouse của bạn rơi vào trạng thái quá tải nhanh hơn.
    

- **Dùng queue để giới hạn số task:** Sai bản chất cơ chế; hãy dùng pool hoặc concurrency.
    

- **Gán priority rất lớn cho mọi task:** Khi mọi thứ đều ưu tiên, nghĩa là không có gì được ưu tiên cả. Mọi task lại quay về vạch xuất phát ngang nhau.
    

- **Mặc định 1 pool slot = 1 CPU:** Không nhất thiết. Slot chỉ là đơn vị capacity ảo do đội platform tự quy ước và phân bổ.
    

> _Mẹo nhỏ:_ Default pool của Airflow có sẵn 128 slots (có thể chỉnh sửa nhưng không thể xóa). Hãy chủ động thiết kế và tạo pool riêng theo từng dependency bên ngoài, thay vì để mọi task tranh giành nhau trong `default_pool`.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Cách sizing thực dụng

Hãy bắt đầu từ quota thực tế của warehouse hoặc API. Luôn giữ lại một khoảng dự phòng (headroom), liên tục đo lường _queue time_ và _service time_, sau đó mới tiến hành điều chỉnh. Một bản capacity plan chuẩn chỉnh đòi hỏi bạn phải quan sát tổng thể cả scheduler, executor, worker và các downstream system đi kèm.