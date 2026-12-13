Một lỗi thiết kế phổ biến là dùng ngày hiện tại của máy để quyết định partition cần xử lý. Cách này có thể đúng trong lần chạy đầu tiên nhưng sai khi retry, backfill hoặc chạy ở timezone khác.

Airflow tách thời điểm task thực thi khỏi kỳ dữ liệu mà DagRun đại diện.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Một ví dụ

![[Pasted image 20261214004521.png]]

Workflow xử lý doanh thu ngày 20/07 có thể thực sự chạy lúc 00:05 ngày 21/07, rồi retry vào ngày 22/07. Dù đồng hồ thay đổi, lần chạy đó vẫn phải xử lý đúng dữ liệu của ngày 20/07.

`data_interval` là khoảng dữ liệu cần xử lý. `logical_date` là mốc logic dùng để định danh lần chạy; nó không đơn giản là thời điểm hiện tại trên worker.

Chẳng hạn báo cáo ngày 20/07 của XómMart chạy lúc 00:10 ngày 21/07, rồi retry vào sáng 22/07. Cả hai lần thử vẫn phải ghi vào partition `2026-07-20`, không được chạy theo ngày trên đồng hồ của worker.

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 là màn hình người vận hành mở khi cần biết một DagRun đang đại diện cho khoảng dữ liệu nào. Ảnh 2 đặt logical date, data interval và thời điểm chạy lên cùng một trục; Ảnh 3 lấy khoảng đó từ execution context.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Ba mốc thời gian cần phân biệt

![[Pasted image 20261214004538.png]]

Với một DAG `@daily` xử lý dữ liệu ngày 20/07:

- `data_interval_start`: đầu khoảng dữ liệu, ví dụ 20/07 lúc 00:00.
    

- `data_interval_end`: cuối khoảng dữ liệu, ví dụ 21/07 lúc 00:00.
    

- `logical_date`: định danh logic của DagRun; với scheduled daily run thông thường, nó trùng `data_interval_start`.
    

Macro `{{ ds }}` biểu diễn `logical_date` theo định dạng `YYYY-MM-DD`. Nó không có nghĩa là “hôm nay” theo đồng hồ của worker.

DagRun cho interval ngày 20/07 thường chỉ được Scheduler tạo sau khi interval kết thúc, tức sau 00:00 ngày 21/07. Tuy nhiên, interval đã đóng không bảo đảm upstream source đã giao đủ dữ liệu; late arrival vẫn cần sensor, asset event, freshness check hoặc chính sách bù dữ liệu.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Vì sao dùng `datetime.now()` dễ gây lỗi?

Giả sử task của ngày 20/07 fail và được retry vào ngày 22/07. Nếu query dựa trên `now()`, task có thể đọc partition 22/07 thay vì tái xử lý đúng interval 20/07.

Hậu quả thường gặp:

- Retry tạo kết quả khác lần chạy đầu.
    

- Backfill ghi nhầm partition hiện tại.
    

- Kết quả phụ thuộc timezone của worker.
    

- Khó tái hiện và audit một DagRun cũ.
    

Processing window nên đến từ Airflow context hoặc templated fields, không đến từ wall clock trong business logic.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Code xử lý theo data interval

![[Pasted image 20261214004613.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3: task lấy `data_interval_start` và `data_interval_end` từ `get_current_context()`.

Logic của code:

- Context chỉ được đọc bên trong task, tại runtime.
    

- `start` và `end` xác định một khoảng bán mở `[start, end)`; record ở đúng `end` thuộc interval kế tiếp.
    

- Hàm `replace_interval` đại diện cho thao tác ghi có kiểm soát theo interval.
    

- Trong implementation thật, hãy dùng bind parameters và transaction/partition overwrite/MERGE theo khả năng của warehouse.
    

Dùng khoảng thời gian thay vì chỉ một chuỗi ngày giúp code hoạt động đúng hơn với lịch hourly, timezone và daylight-saving transitions.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) `schedule`, timetable và ý nghĩa nghiệp vụ

`schedule="@daily"` là cách ngắn để tạo lịch hằng ngày. Với yêu cầu phức tạp hơn, timetable xác định khi nào DagRun được tạo và data interval của nó là gì.

Không phải mọi DAG đều có semantics giống nhau:

- Time-based DAG có data interval do timetable tạo.
    

- Asset-scheduled DAG được kích hoạt bởi asset update event.
    

- Manual run không nên được giả định có cùng bối cảnh nghiệp vụ với scheduled run nếu pipeline chưa định nghĩa rõ cách xử lý.
    

----------------------------------------

#### Kết luận

`logical_date` định danh logic cho run; `data_interval_start/end` mô tả khoảng dữ liệu. Thiết kế task theo interval giúp retry và backfill tái tạo cùng một phép xử lý thay vì phụ thuộc vào ngày thực thi.  

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Pipeline của bạn đang lọc dữ liệu bằng `now()` hay bằng interval do orchestrator cung cấp?