Airflow được thiết kế để task có thể retry và workflow có thể chạy lại. Nếu một task ghi dữ liệu không an toàn khi thực thi nhiều lần, chính cơ chế retry sẽ tạo duplicate hoặc trạng thái dở dang.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Hai câu hỏi kiểm tra

- Nếu chạy cùng một task hai lần cho cùng ngày dữ liệu, kết quả cuối có bị nhân đôi không?  
    => Nếu không, write path có tính idempotent.
    

- Nếu task fail giữa lúc ghi, người đọc có nhìn thấy dữ liệu nửa cũ nửa mới không?  
    => Nếu không, thao tác có tính atomic ở ranh giới đã chọn.
    

Hãy hình dung task nạp 10.000 đơn hàng XómMart đã ghi xong nhưng mất kết nối trước khi báo `success`. Airflow retry là hành vi hợp lý. Nếu câu lệnh chỉ append thêm 10.000 dòng, dữ liệu bị nhân đôi. Nếu task thay đúng partition hoặc `MERGE` theo khóa đơn hàng ổn định, lần retry có thể đưa hệ thống về cùng kết quả cuối.

![[Pasted image 20261214005130.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) **Ảnh 1** cho thấy một điều rất bình thường trong vận hành: cùng một DAG có nhiều lần chạy, và có lần phải chạy lại.  
> ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) **Ảnh 2** so sánh các chiến lược ghi dữ liệu.  
> ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) **Ảnh 3** đặt ba mẫu SQL cạnh nhau để thấy pattern nào dễ tạo bản ghi trùng.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Idempotent và atomic khác nhau như thế nào?

![[Pasted image 20261214005150.png]]

- Idempotent: chạy lại cùng một input nhiều lần vẫn tạo ra cùng trạng thái cuối mong muốn.
    

- Atomic: một lần ghi hoặc thành công trọn vẹn, hoặc không để lại trạng thái một phần có thể quan sát được.
    

Một pipeline có thể idempotent nhưng chưa atomic. Ví dụ, delete rồi insert có thể cho kết quả cuối đúng khi chạy lại, nhưng nếu task fail giữa hai câu lệnh và warehouse không bọc chúng trong transaction, downstream có thể nhìn thấy partition trống.

> Retry an toàn cần xem xét cả hai thuộc tính.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Append thuần: đơn giản nhưng dễ duplicate

![[Pasted image 20261214005227.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, mẫu 1.

Câu lệnh append cùng partition sẽ chèn lại các row nếu task retry sau khi write thành công nhưng trước khi Airflow nhận được trạng thái success. Append chỉ an toàn nếu downstream có khóa duy nhất, deduplication hoặc source event ID bảo đảm exactly-once ở lớp dữ liệu.

Airflow orchestration tự nó không cung cấp exactly-once delivery cho side effects của task.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Thay partition trong transaction

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, mẫu 2.

Logic:

- Xóa dữ liệu của đúng partition đang xử lý.
    

- Nạp lại partition từ staging.
    

- Bọc hai thao tác trong transaction để tránh trạng thái trung gian.
    

Khả năng transaction, partition overwrite hoặc atomic swap khác nhau giữa Postgres, BigQuery, Snowflake, Spark và các lakehouse table formats. Cần dùng primitive mà hệ đích thực sự hỗ trợ, không giả định mọi warehouse có semantics giống nhau.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) MERGE theo khóa ổn định

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, mẫu 3.

MERGE phù hợp khi:

- Target có business key ổn định.
    

- Source đã được deduplicate theo key.
    

- Quy tắc update có tính deterministic.
    

- Late-arriving và deleted records có policy rõ ràng.
    

Nếu source có nhiều row trùng một key, kết quả MERGE có thể lỗi hoặc không xác định tùy engine. Vì vậy, dùng MERGE không tự động làm pipeline idempotent.

----------------------------------------

####  ![4️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/td7/1/16/34_20e3.png) Watermark chưa phải là idempotency

Watermark giúp giới hạn phạm vi đọc, ví dụ chỉ lấy records có `updated_at` lớn hơn checkpoint. Nhưng nếu task ghi thành công rồi fail trước khi cập nhật checkpoint, lần retry vẫn có thể đọc lại dữ liệu cũ.

Watermark cần đi cùng checkpoint atomic hoặc dedupe/MERGE, overlap window và chính sách xử lý late/out-of-order events.

----------------------------------------

#### Kết luận

Airflow có thể retry task, storage layer phải bảo đảm retry không phá dữ liệu. Hãy chọn pattern ghi theo khả năng của hệ đích, kiểm soát source uniqueness và thiết kế cả idempotency lẫn atomicity.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Pipeline của bạn đang dùng partition overwrite, MERGE hay append kèm dedupe?