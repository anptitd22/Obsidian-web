Airflow bản chất là chạy code do các DAG author cung cấp. Vì vậy, bài toán security không thể chỉ dừng lại ở màn hình đăng nhập. Chúng ta phải xét tới toàn diện: API, secrets, worker, metadata database và đặc biệt là **ranh giới độ tin cậy** giữa các đội với nhau.

------------------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Hai lớp bảo vệ cần tách bạch rõ ràng

**Authentication/Authorization** quyết định ai được xem hoặc thao tác trên UI và API. **Runtime Isolation** quyết định đoạn code của task đó được phép chạm tới database, bucket, network và secret nào. Có Role-Based Access Control (RBAC) trên giao diện không đồng nghĩa với việc code của hai đội đã được cô lập hoàn toàn.

_Câu chuyện ở XómMart:_ Đội Analytics và đội Marketing có thể bị giới hạn để không nhìn thấy Connection của nhau trên UI. Nhưng nếu task của cả hai đội đều chạy bằng cùng một _service account_ có quyền đọc toàn bộ data warehouse, thì ranh giới dữ liệu thực chất vẫn rất yếu ớt. **Chiếc thẻ quẹt cửa ra vào UI và chìa khóa mở kho hàng data là hai lớp bảo vệ hoàn toàn khác nhau.**

![[Pasted image 20261214011249.png]]

- **Ảnh 1:** Cho thấy phần người dùng có thể nhìn thấy và thao tác với Connection trên giao diện Airflow. Nhưng đó chỉ là lớp vỏ bọc, quyền của service account khi task thực sự chạy mới là yếu tố cốt tử.
    

![[Pasted image 20261214011257.png]]

- **Ảnh 2:** Bản đồ vẽ các ranh giới bảo mật trong hệ thống.
    

![[Pasted image 20261214011304.png]]

- **Ảnh 3:** Checklist kiểm tra bảo mật (Code/CLI).
    

------------------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Auth Manager và nguyên tắc Least Privilege

Airflow 3 sử dụng Auth Manager dưới dạng pluggable cho việc xác thực và phân quyền; chỉ một Auth Manager được hoạt động tại một thời điểm.

- **Simple Auth Manager** là mặc định, nhưng nó chỉ phù hợp cho môi trường đơn giản hoặc development.
    

- **Production** đòi hỏi bạn phải chọn giải pháp tương thích với hệ thống IdP (Identity Provider), RBAC và audit của tổ chức.
    

Tuyệt đối không bật chế độ “all admins” ngoài môi trường cô lập. Hãy tách bạch rõ ràng các role: _Viewer, Operator, DAG Author_ và _Platform Admin_. API cũng bắt buộc phải đặt sau TLS, đi kèm các lớp authentication và network controls nghiêm ngặt.

------------------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Multi-Team ở bản 3.3 làm được gì - và chưa làm được gì?

Tính năng Multi-Team trên Airflow 3.3 có thể scope DAG bundle, Variables, Connections, Pools, XCom và executor theo từng team.

 ![🚨](https://static.xx.fbcdn.net/images/emoji.php/v9/t45/1/16/1f6a8.png) **Nhưng lưu ý:** Đây mới chỉ là bản preview, chưa phải là _full multi-tenancy_. Các team vẫn phải chia sẻ chung scheduler, metadata DB và hạ tầng bên dưới. Chính tài liệu security của Airflow cũng cảnh báo rằng _task-level isolation_ vẫn chưa hoàn chỉnh.

Với những đoạn code không nằm chung trust domain hoặc đòi hỏi tuân thủ khắt khe, giải pháp tốt nhất là: **Dùng deployment riêng, service account riêng và thiết lập network/storage boundary riêng**, thay vì chỉ phó mặc vào UI/API RBAC.

>  ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) _Xem Ảnh 3 để biết các lệnh kiểm tra Auth Manager, config multi-team và permission file._

------------------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Security checklist thực tế cho Data Engineer

#### **Secrets:** Phải lấy từ secrets backend/Connection và được rotate định kỳ.

- **Worker Identity:** Chỉ cấp quyền trên đúng bucket/schema/API mà task đó cần.
    

- **Logging:** Tuyệt đối không log credential, token hay dữ liệu PII ra ngoài nếu không có nhu cầu.
    

- **Dependencies:** Pin và scan lỗ hổng trên các dependencies/provider images thường xuyên.
    

- **Encryption:** Phải mã hóa in-transit, bảo vệ nghiêm ngặt encryption key và signing key.
    

- **Audit:** Theo dõi sát sao quyền trigger, clear task, edit Variable/Connection và quyền truy cập xem log.
    

- **DAG Review:** Khi review code, bắt buộc phải check các rủi ro về shell injection, SQL injection, arbitrary template input và các kết nối outbound network bất thường.
    

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) **Các DAG author trong môi trường Data của bạn có đang nằm trong cùng một trust boundary không?**