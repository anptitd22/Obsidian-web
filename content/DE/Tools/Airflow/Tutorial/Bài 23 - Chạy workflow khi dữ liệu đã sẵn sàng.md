**Time schedule** trả lời cho câu hỏi: _"Đến giờ chưa?"._ Trong khi đó, **Asset-aware scheduling** trả lời: _"Dữ liệu đầu vào cần thiết đã được cập nhật xong chưa?"_. Đây là hai semantics hoàn toàn khác biệt trong Data Engineering.

---
![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Asset trong Airflow là gì?

Asset là một định danh logic cho một đơn vị dữ liệu mà workflow tạo ra hoặc sử dụng (chẳng hạn như một bảng trong Data Warehouse hay một file trên Cloud Storage).

**Asset event** ghi nhận rằng một producer đã cập nhật asset đó. Tuy nhiên, nó **không** tự chứng minh dữ liệu bên trong đã đúng schema hay đạt chất lượng.

  
_Câu chuyện ở XómMart:_ Dashboard Sales của chúng ta cần dữ liệu từ cả `orders` và `customers`. Nếu bạn chốt cứng lịch chạy vào lúc 06:00 sáng, đó thực chất chỉ là một lời đoán rằng hai nguồn dữ liệu kia đã sẵn sàng. Thay vào đó, nếu bạn schedule theo điều kiện `orders & customers`, bạn đang mô tả đúng bản chất nghiệp vụ: workflow consumer run chỉ được tạo ra khi cả hai asset này có cập nhật mới. Dĩ nhiên, Quality gate vẫn phải làm nhiệm vụ kiểm tra nội dung trước khi publish.

> **Lưu ý qua ảnh minh họa:**  

![[Pasted image 20261214011518.png]]

- **Ảnh 1:** Cho thấy một Asset trong Airflow cùng các DAG đóng vai trò producer hoặc consumer nó. Đây là nơi các dependency dữ liệu hiển thị trực quan, thay vì bị giấu kín trong một cái lịch chạy 06:00 cứng nhắc.
    

![[Pasted image 20261214011625.png]]

- **Ảnh 2:** Minh họa mối quan hệ vòng đời giữa producer, event và consumer.
    

![[Pasted image 20261214011636.png]]

- **Ảnh 3:** Code ví dụ yêu cầu cả hai asset cùng sẵn sàng (toán tử AND).
    

-------------------------------------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Asset event không chỉ là dependency giữa hai DAG

Task producer sẽ khai báo tài sản nó tạo ra qua tham số `outlets`. Khi task này chạy thành công, Airflow sẽ tự động ghi nhận một asset event. Ở chiều ngược lại, Consumer có thể linh hoạt schedule theo các kịch bản:

- Chỉ phụ thuộc vào **một asset** duy nhất.
    

- `asset_a & asset_b`: Đợi **cả hai** được cập nhật.
    

- `asset_a | asset_b`: Chạy ngay khi **một trong hai** được cập nhật.
    

- Kết hợp song song cả cron và trạng thái Asset khi điều kiện nghiệp vụ bắt buộc có cả hai.
    

 ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) _Xem Ảnh 3 để tham khảo cấu hình producer và consumer dùng biểu thức AND._

**Cảnh báo:** Asset URI bản chất chỉ là định danh logic, nó không tự động kiểm tra xem file/table có thực sự tồn tại ở database hay không. Task producer vẫn phải gánh trách nhiệm bảo đảm tính toàn vẹn của transaction và đi qua quality gate trước khi phát đi event.

-------------------------------------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) AssetWatcher cho các event từ bên ngoài

**AssetWatcher** sử dụng một trigger tương thích (`BaseEventTrigger`) để pull hoặc monitor các event source từ hệ thống bên ngoài.

_Quy tắc:_ Tuyệt đối không dùng trigger dựa trên một điều kiện luôn đúng, vì nó sẽ tạo ra vòng lặp rescheduling vô hạn làm sập hệ thống. Component Triggerer dùng cho tính năng này phải được lập capacity-plan và giám sát cực kỳ chặt chẽ.

-------------------------------------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Partition-aware scheduling trong Airflow 3.3

Sử dụng **Partition key** cho phép chúng ta biểu diễn các bản cập nhật theo từng phân vùng (ngày/giờ/category), thay vì coi toàn bộ asset là một khối dữ liệu khổng lồ. Airflow bản 3.3 đã mở rộng các mapper để hỗ trợ rollup, fan-out, fixed keys và tích hợp wait policy đi kèm.

Tuy nhiên, đây là vùng API mới và phức tạp. Trước khi mang lên production, bạn bắt buộc phải:

- Chốt hạ rõ ràng **partition contract** và thống nhất timezone.
    

- Giới hạn mức độ **fan-out** để tránh phình to task; theo dõi sát các cấu hình scheduler liên quan.
    

- Test kỹ lưỡng các kịch bản: missing events, late events, duplicate events và kịch bản backfill dữ liệu cũ.
    

- Pin minor version của Airflow và đọc thật kỹ release notes mỗi khi định nâng cấp.
    

- **Tuyệt đối không** dùng asset event như một message bus để nhồi nhét các payload dung lượng lớn.
    

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) **Nhìn lại hệ thống của bạn: Workflow nào đang thực sự cần chạy theo trạng thái dữ liệu thay vì bị trói buộc bởi chiếc đồng hồ?**