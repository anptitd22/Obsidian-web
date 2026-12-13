Một pipeline có thể chạy thành công về mặt kỹ thuật nhưng vẫn tạo dữ liệu sai: số dòng bằng 0, khóa bị null, doanh thu âm hoặc partition chưa đủ. Nếu bước publish vẫn tiếp tục, dashboard sẽ hiển thị dữ liệu không đạt contract.

Quality gate biến điều kiện chất lượng thành một task rõ ràng trong DAG. Downstream chỉ được chạy khi gate thành công.

----------------------------------------

####  **![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png)_Chạy xong_  khác dữ liệu dùng được

Một câu SQL có thể hoàn tất mà không phát sinh lỗi, nhưng bảng kết quả vẫn có doanh thu âm hoặc thiếu `customer_id`. Quality gate là một task kiểm tra điều kiện xuất bản. Nếu điều kiện không đạt, downstream publish phải bị chặn.

Ví dụ, XómMart nạp đủ file nhưng 18% đơn hàng thiếu mã cửa hàng do lỗi mapping. Task SQL vẫn chạy xanh. Quality gate phải biến tỷ lệ bất thường đó thành trạng thái `failed`, nếu không dashboard sẽ được làm mới bằng dữ liệu sai mà hệ thống vẫn báo thành công.

![[Pasted image 20261214005729.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 là nơi bạn mở một task quality check để xem nó đã kiểm tra lần chạy nào, trạng thái ra sao và log nằm ở đâu. Ảnh 2 đặt gate đúng vị trí trước bước publish; Ảnh 3 có hai cách viết kiểm tra.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Quality gate khác logging như thế nào?

![[Pasted image 20261214005755.png]]

Logging chỉ ghi nhận một quan sát. Quality gate đưa ra quyết định điều phối:

- Pass: downstream được phép tiếp tục.
    

- Fail: task thất bại và downstream theo trigger rule mặc định không chạy.
    

Một gate tốt cần có:

- Phạm vi dữ liệu rõ ràng, thường theo data interval hoặc partition.
    

- Điều kiện có thể đo được.
    

- Error message đủ thông tin để điều tra.
    

- Owner và quy trình xử lý khi vi phạm.
    

- Chi phí query phù hợp với SLA của pipeline.
    

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Custom business gate

![[Pasted image 20261214005852.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần Custom business gate.

Logic của code:

- Task đọc đúng `data_interval_start/end` từ context.
    

- `count_bad_sales` đại diện cho parameterized query đếm records vi phạm trong interval.
    

- Nếu có lỗi, task raise `AirflowFailException` để thất bại ngay.
    

- `retries=0` phù hợp khi vi phạm là deterministic data error và retry không thể tự chữa.
    

Không nên áp dụng `retries=0` cho mọi quality check. Nếu failure đến từ network hoặc warehouse tạm thời, retry có giới hạn vẫn có giá trị. Cần phân biệt data failure với infrastructure failure.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Provider SQL check

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần Provider SQL check.

`SQLColumnCheckOperator` khai báo checks trên các cột:

- `amount` không được có minimum nhỏ hơn 0.
    

- `customer_id` phải có số lượng null bằng 0.
    

Operator dùng Connection `warehouse` và để Common SQL provider thực hiện query/check lifecycle. Đây là lựa chọn phù hợp cho các rule dạng column metrics; business contract phức tạp có thể cần custom SQL, dbt tests hoặc một data quality platform chuyên dụng.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Gate nên đặt ở đâu?

Một luồng task thường dùng:

> build marts → quality gate → publish/refresh BI

Nguyên tắc:

- Kiểm tra càng gần nơi dữ liệu được tạo càng tốt.
    

- Không publish trước khi gate pass.
    

- Tách warning khỏi blocking rule; không biến mọi anomaly nhỏ thành outage.
    

- Lưu metrics để theo dõi xu hướng, không chỉ pass/fail.
    

- Alert phải chứa DAG, task, interval, rule vi phạm và log URL.
    

dbt tests và Airflow gate không loại trừ nhau. dbt tests kiểm contract trong transformation graph; Airflow quyết định workflow nào được phép tiếp tục dựa trên kết quả đó và các checks liên hệ thống.

----------------------------------------

#### Kết luận

Data quality chỉ có tác dụng vận hành khi kết quả kiểm tra ảnh hưởng rõ ràng đến workflow state. Hãy tách data failure khỏi infrastructure failure, đặt gate trước publish và cung cấp đủ context cho người trực vận hành.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Rule nào trong hệ thống của bạn nên block pipeline, và rule nào chỉ nên cảnh báo?