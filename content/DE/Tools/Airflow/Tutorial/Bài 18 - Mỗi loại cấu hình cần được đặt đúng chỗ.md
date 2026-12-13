Một lỗi thiết kế phổ biến là nhét mọi giá trị vào Airflow Variables. Kết quả: input của từng run, cấu hình deployment và credential bị trộn thành một namespace khó kiểm soát.

----------------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Bắt đầu từ vòng đời của giá trị

Giá trị chỉ áp dụng cho một lần chạy thuộc Params. Giá trị được chèn vào trường hỗ trợ template thuộc Jinja. Cấu hình runtime dùng chung có thể thuộc Variables. Endpoint và thông tin xác thực thuộc Connections hoặc secrets backend.

Khi Finance của XómMart yêu cầu full refresh 14 ngày, `mode=full` và `lookback_days=14` là Params của lần chạy đó. Tên Connection tới warehouse không nên nhập lại mỗi lần. Password càng không nên nằm trong Params hay Variable chỉ vì hai chỗ này dễ lấy.

![[Pasted image 20261214010903.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 là form người vận hành thật sự nhìn thấy khi chạy DAG thủ công. Một input tốt cần có tên, kiểu dữ liệu và giới hạn rõ ràng để người dùng không phải đoán. Ảnh 3 là bản đồ bốn kênh cấu hình; Ảnh 4 validation bằng JSON Schema.

----------------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Bốn loại giá trị, bốn mục đích

![[Pasted image 20261214010917.png]]

- **Params:** input theo DagRun, có default và validation bằng JSON Schema; phù hợp cho manual trigger/backfill operation.
    

- **Jinja templates:** render giá trị runtime vào trường có hỗ trợ templating.
    

- **Variables:** cấu hình runtime toàn cục hoặc theo môi trường; không phải kênh truyền dữ liệu giữa task.
    

- **Connections/secrets backend:** endpoint và credential; không đưa secret vào Params hay source code.
    

Nếu tích hợp cũ cần đọc raw run configuration, truy cập qua `dag_run` API/context thay vì context variable `conf` đã bị loại khỏi Airflow 3. Với input do người vận hành nhập, Params thường tốt hơn vì có schema, default và Trigger UI rõ ràng.

![[Pasted image 20261214010927.png]]

>  ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) Xem Ảnh 3 để đọc code Params hoàn chỉnh.

Logic:

- `mode` chỉ nhận `incremental` hoặc `full`.
    

- `lookback_days` bị chặn trong khoảng an toàn.
    

- Task lấy `context["params"]`, vì `dag.params` chỉ chứa default lúc parse, không phải override của DagRun.
    

- `render_template_as_native_obj=True` giữ kiểu số khi Jinja render vào templated field.
    

----------------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Params không phải ranh giới bảo mật

Validation giúp ngăn input sai kiểu hoặc ngoài phạm vi, nhưng không biến input thành an toàn cho SQL/shell. Không nối chuỗi tùy ý vào query hoặc command. Ưu tiên bind parameters, allow-list và operator/provider API phù hợp.

Với scheduled DAG, default Params phải hợp lệ. Với `schedule=None`, bạn có thể yêu cầu người vận hành nhập giá trị hợp lệ khi trigger.

----------------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Tránh I/O ở top-level

Không gọi `Variable.get()` hàng loạt ngay khi file DAG được parse. Scheduler và DAG Processor đọc lại file thường xuyên; mỗi lần truy cập metadata DB ở cấp ngoài cùng đều có thể làm chậm toàn hệ thống. Nếu cấu hình làm thay đổi số lượng hoặc quan hệ giữa các task, nên dùng biến môi trường hoặc file Python config được triển khai cùng DAG bundle.