Pipeline thường phải chờ file, upstream job, API response hoặc một external event. Cách chờ ảnh hưởng trực tiếp đến worker capacity, latency và độ phức tạp vận hành.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Chờ và báo lỗi là hai trách nhiệm

Sensor là task chuyên kiểm tra một điều kiện cho đến khi điều kiện đúng hoặc hết thời gian. Deferrable Operator có thể chuyển giai đoạn chờ sang Triggerer để giải phóng worker. Alerting chỉ thông báo trạng thái; nó không tự sửa lỗi và không thay retry.

File đơn hàng XómMart thường tới lúc 01:00 nhưng hôm nay trễ đến 03:00. Một worker không nên ngồi giữ chỗ hai tiếng chỉ để hỏi “file tới chưa?”. `reschedule` hoặc deferral cho phép phần compute phục vụ việc khác trong lúc workflow chờ.

![[Pasted image 20261214005939.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Khi source đến muộn, Ảnh 1 là nơi người trực sẽ mở để biết task đang thật sự chờ, đã timeout hay đã lỗi. Ảnh 2 so sánh các cách chờ; Ảnh 3 là sensor code và Ảnh 4 là notifier code.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Ba cơ chế chờ thường gặp

![[Pasted image 20261214005950.png]]

- **`poke`**: sensor chạy và giữ worker slot giữa các lần kiểm tra. Đơn giản, phù hợp khi thời gian chờ rất ngắn.
    

- **`reschedule`**: sensor kiểm tra rồi nhả worker slot; Scheduler đưa task quay lại sau `poke_interval`. Phù hợp với polling theo chu kỳ dài hơn.
    

- **Deferrable operator/sensor**: operator suspend và giao phần chờ cho một async Trigger chạy trên Triggerer; khi event xảy ra, Scheduler queue task để resume trên worker.
    

Deferral giải phóng worker trong giai đoạn chờ nhưng vẫn dùng triggerer capacity và metadata state. Deployment cần vận hành Triggerer đủ capacity và high availability theo yêu cầu.  

**_Lưu ý quan trọng:_** không thể gọi cơ chế deferral tùy ý bên trong một TaskFlow Python function hoặc PythonOperator. Deferral là behavior của class-based operator có triển khai Trigger phù hợp. `@task.sensor` hỗ trợ `poke` và `reschedule`, không tự biến thành deferrable operator.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Sensor ở chế độ reschedule

![[Pasted image 20261214010005.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3: Sensor ở chế độ `reschedule`.

Logic của code:

- `@task.sensor` tạo sensor từ một Python callable.
    

- Mỗi 300 giây, sensor kiểm tra object key.
    

- Sau tối đa 3600 giây, task timeout nếu điều kiện chưa đạt.
    

- `mode="reschedule"` nhả worker slot giữa các lần kiểm tra.
    

- Argument chứa `{{ ds }}` đi qua templated field của decorated task, nên được render theo DagRun.
    

- `PokeReturnValue.is_done=True` kết thúc sensor; có thể kèm `xcom_value` nhỏ nếu downstream cần metadata.
    

Function `check_s3_key` trong ảnh là adapter minh họa; production nên ưu tiên provider sensor/hook đã có sẵn authentication, logging và error handling.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Alerting bằng Notifier

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 4: cảnh báo bằng Slack notifier.

Logic của code:

- `send_slack_notification` tạo callback từ Slack provider.
    

- Callback được gắn ở DAG level để gửi thông báo khi DagRun thất bại theo lifecycle callback tương ứng.
    

- Message dùng template context để đưa `dag_id` và `ds` vào cảnh báo.
    

- `slack_conn_id` tham chiếu Connection; token không nằm trong DAG code.
    

Trong hệ thống lớn, cảnh báo nên thêm environment, run ID, owner, severity và log URL; đồng thời deduplicate để một sự cố không tạo hàng trăm thông báo giống nhau.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Sensor hay Asset scheduling?

- Sensor phù hợp khi cần polling một điều kiện hoặc provider có sensor/trigger tương ứng.
    

- Asset scheduling phù hợp khi Airflow nhận được asset update event từ producer task hoặc watcher tương thích.
    

- Time schedule phù hợp khi business event thực sự là thời gian, không phải sự xuất hiện của dữ liệu.
    

Việc Airflow ghi nhận được sự kiện của một Asset không có nghĩa mọi sự kiện bên ngoài tự động đi vào Airflow. Nếu nguồn nằm ngoài hệ thống, đội ngũ vẫn cần cơ chế theo dõi hoặc tích hợp, đồng thời quy định rõ điều gì xảy ra khi việc nhận sự kiện thất bại.

----------------------------------------

#### Kết luận

Chọn cơ chế chờ theo latency, source capability và tài nguyên: `poke` cho chờ ngắn, `reschedule` cho polling thưa, deferrable operator cho provider có Trigger phù hợp. Alerting phải cung cấp context hành động được, không chỉ báo “failed”.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Trong deployment của bạn, task chờ đang tiêu tốn worker slot hay đã dùng reschedule/deferrable operators?