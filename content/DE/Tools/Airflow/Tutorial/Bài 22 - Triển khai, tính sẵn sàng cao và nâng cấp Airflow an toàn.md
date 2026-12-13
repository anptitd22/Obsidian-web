Một DAG viết đúng logic vẫn hoàn toàn có thể gãy nếu chạy trên một platform mong manh. Để hệ thống đạt chuẩn _Production Readiness_, bạn cần một metadata database bền vững, sự dự phòng của các component, chốt chặt phiên bản và một quy trình nâng cấp có khả năng rollback an toàn.

-----------------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Upgrade Airflow là thay cả một hệ thống

Nâng cấp một deployment Airflow không chỉ đơn giản là đổi version tag. Nó bao gồm: Airflow core, provider packages, Python dependencies, metadata schema, container image và có thể cả Helm chart. Việc thay đổi một version tag nhỏ cũng có thể kéo theo việc migrate toàn bộ database và làm thay đổi public behavior của hệ thống.

Giả sử DAG của XómMart vẫn parse thành công sau khi nâng cấp, nhưng provider SQL lại đổi cách render một trường khiến partition query bị lệch mất một ngày. Rõ ràng, UI mở lên xanh mượt không có nghĩa là quá trình upgrade đã an toàn. Môi trường Staging cần phải chạy thử đúng những workflow mang tính đại diện (bao gồm cả một lần chạy dữ liệu lịch sử) và test kỹ luồng lấy secret.

**Lưu ý qua ảnh minh họa bên dưới:**

![[Pasted image 20261214011350.png]]

- **Ảnh 1:** Sau một lần nâng cấp, đây là nơi bạn phải nhìn đầu tiên để xem các component đã trở lại trạng thái khỏe mạnh hay chưa. Tuy nhiên, nó chỉ là bước _smoke test_ mở đầu, không phải bằng chứng đảm bảo mọi DAG vẫn cho kết quả đúng.
    

![[Pasted image 20261214011400.png]]

- **Ảnh 2:** Mô tả vòng đời triển khai.
    

![[Pasted image 20261214011408.png]]

- **Ảnh 3:** Runbook rút gọn dành cho quá trình nâng cấp.
    

-----------------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Những nền móng không được phép bỏ qua

- **Database:** Sử dụng external database được hỗ trợ như PostgreSQL hoặc MySQL. Tuyệt đối **không dùng SQLite cho production**.
    

- **Base & Pinning:** Sử dụng official Airflow image/constraints hoặc official Helm chart làm nền móng, sau đó tiến hành _pin_ phiên bản của core, providers và các dependencies.
    

- **HA & Capacity:** Chạy nhiều scheduler để đảm bảo High Availability khi kiến trúc và database cho phép. Các thành phần như Triggerer, DAG Processor, API Server cũng cần được thiết lập _health check_ và có bản _capacity plan_ cụ thể.
    

- **Storage & Backup:** Bật Remote logs, đảm bảo phân phối DAG an toàn và thiết lập backup metadata DB định kỳ.
    

- **Security & Image:** Tách biệt secrets/config ra khỏi image. Container image phải là _immutable_ và luôn truy vết được.
    

-----------------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Upgrade là một cuộc Migration, không chỉ là thay tag image

>  ![📌](https://static.xx.fbcdn.net/images/emoji.php/v9/tac/1/16/1f4cc.png) _Xem Ảnh 3 để lấy runbook rút gọn._

**Luồng an toàn chuẩn mực:**

- Đọc kỹ Release notes, Upgrade guide và tính tương thích của provider.
    

- Backup metadata DB và **phải kiểm tra khả năng restore**.
    

- Chạy lệnh `airflow config lint`, import tests và DAG tests trên image mới.
    

- Dry-run hoặc kiểm tra database migrations theo hướng dẫn của từng phiên bản.
    

- Rehearse (diễn tập) trên bản sao Staging với workload đại diện.
    

- Lên kế hoạch bảo trì (maintenance/rollout plan), migrate DB bằng đúng lệnh CLI chuẩn, rồi mới tiến hành rollout từng component.
    

- Thực hiện Smoke test trên toàn bộ hệ thống: scheduling, execution, logs, callbacks, secrets và API.
    

>  ![🚨](https://static.xx.fbcdn.net/images/emoji.php/v9/t45/1/16/1f6a8.png) **Cảnh báo:** Không được tùy tiện _downgrade schema_. Quá trình rollback cần được thiết kế và diễn tập trước. Có những thay đổi ở Database là _không thể đảo ngược_ chỉ bằng cách quay lại image cũ.

-----------------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) HA không có nghĩa là cứ chạy hai bản mọi thứ

High Availability đòi hỏi bạn phải loại bỏ hoàn toàn các điểm gây lỗi hệ thống thực sự: database, broker, object storage, signing/encryption keys, network và credential store.

Đồng thời, quản trị viên phải liên tục giám sát các nguy cơ tiềm ẩn như: split-brain, queue backlog và kiểm tra component heartbeat.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) **Lần gần nhất đội Data của bạn diễn tập restore lại metadata DB là khi nào?**