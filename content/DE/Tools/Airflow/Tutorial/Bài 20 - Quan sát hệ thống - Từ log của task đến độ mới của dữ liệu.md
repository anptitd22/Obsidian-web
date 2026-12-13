**_Hệ thống có log_** chưa đồng nghĩa với việc hệ thống đó **_observable_**. Khi một incident xảy ra, đội ngũ vận hành không chỉ cần xem dòng báo lỗi, mà phải biết chính xác: lỗi ở workflow nào, tác động tới vùng dữ liệu nào, capacity đang nghẽn ở đâu, và ai là người vừa thay đổi trạng thái hệ thống.

------------------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Observability là để trả lời câu hỏi, không chỉ để thu thập dữ liệu

**Log** giải thích lý do một task chạy (hoặc tạch). **Metrics** cho thấy xu hướng vận hành. **Trace** nối lại đường đi của dữ liệu qua nhiều thành phần. **Health** xác nhận component nào còn sống. Và quan trọng nhất: **Freshness** cho biết dữ liệu có đến tay người dùng đúng hạn hay không.

Hãy hình dung: Một buổi sáng, toàn bộ task của hệ thống XómMart đều báo xanh (thành công) vào lúc 07:20. Về mặt kỹ thuật, DAG chạy hoàn hảo. Nhưng với đội Finance - những người cần dashboard sẵn sàng lúc 07:00 - data product này đã vi phạm cam kết (SLA).

Vì vậy, một dashboard vận hành đúng nghĩa phải đặt _trạng thái task_ nằm cạnh _độ mới của dữ liệu_ và _tác động tới người dùng_, chứ không chỉ đơn thuần là đếm số lượng ô màu xanh.

**Lưu ý qua ảnh minh họa:**

![[Pasted image 20261214011145.png]]

- **Ảnh 1:** Màn hình tổng quan giúp người trực hệ thống trả lời cực nhanh: Thành phần nào đang mất tín hiệu? Có bao nhiêu task đang lỗi?
    

![[Pasted image 20261214011155.png]]

- **Ảnh 2:** Cách phân nhóm các loại tín hiệu trọng yếu cần theo dõi.
    

![[Pasted image 20261214011203.png]]

- **Ảnh 3:** Bộ lệnh CLI kiểm tra tối thiểu trong quá trình troubleshooting.
    

------------------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Năm lớp tín hiệu bắt buộc phải có

- **Logs:** Chi tiết từng `task attempt`. Với môi trường production nhiều node, bắt buộc phải thiết lập remote logging và chính sách retention phù hợp.
    

- **Metrics:** Scheduler heartbeat, số lượng queued/running tasks, queue delay, duration, retry, zombie/orphan tasks và số slots mà executor đang dùng.
    

- **Traces:** Sử dụng OpenTelemetry để nối liền dấu vết đi qua cả Airflow và các hệ thống bên ngoài (khi đã instrument đúng chuẩn).
    

- **Health:** Dùng endpoint/CLI để liên tục kiểm tra sức khỏe của scheduler, triggerer, DAG Processor, metadata DB và các component liên quan.
    

- **Audit logs:** Ghi nhận mọi hành động thay đổi qua UI/API. (Lưu ý: Audit không thể dùng để thay thế log ứng dụng).
    

>  ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) _Xem Ảnh 3 để tham khảo bộ lệnh kiểm tra tối thiểu: import errors, jobs health, config và state-store cleanup dry-run._

------------------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Một Dashboard tốt phải trả lời được câu hỏi kinh doanh

Đừng chỉ chăm chăm nhìn vào biểu đồ CPU hay RAM. Để thực sự làm chủ hệ thống, hãy theo dõi:

- **Success rate** và **Time-to-recovery**.
    

- **Scheduled-to-start delay** và **Task queue time**.
    

- **End-to-end duration** đo lường theo percentile (P90, P95).
    

- **Data freshness** hoặc khoảng thời gian từ lần chạy thành công gần nhất.
    

- Số lượng **retry**, **timeout** và **deadline miss**.
    

- Mức độ bão hòa của Pool (**Pool saturation**) và sức chứa của Executor (**Executor capacity**).
    

>  ![💡](https://static.xx.fbcdn.net/images/emoji.php/v9/t3c/1/16/1f4a1.png) _Tư duy cốt lõi:_ Task màu xanh nhưng dữ liệu trễ 3 giờ... thì đó vẫn là một incident dữ liệu!

------------------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Alert phát ra là phải hành động được

Một alert rác sẽ làm lờn cảm giác của người trực. Alert chuẩn phải có đủ: `dag_id`, `run_id`, task, attempt, interval/partition, owner, mức độ nghiêm trọng, link dẫn thẳng đến log và một runbook hướng dẫn xử lý.

Đồng thời, hãy chống lại bão cảnh báo bằng các cơ chế: deduplication, routing) và escalation. Tuyệt đối **không** đưa secret, access token hay payload nhạy cảm vào nội dung log/alert.

> _Lưu ý cập nhật:_ Airflow 3 đã chính thức loại bỏ cơ chế SLA cũ. `Deadline Alerts` là cơ chế kế nhiệm xuất hiện từ bản 3.1, nhưng tính đến tài liệu bản 3.3 nó vẫn đang được gắn mác _experimental_. Đội Data Engineer cần đánh giá kỹ độ ổn định trước khi dùng nó làm thước đo cam kết duy nhất với user.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) **Dashboard Airflow hiện tại của bạn chỉ đang đo lường sức khỏe hệ thống, hay đã đo được cả độ mới của dữ liệu?**