Chúng ta đã đi từ câu hỏi “vì sao cần orchestrator?” đến kiến trúc Airflow 3, scheduling, XCom, idempotency, dbt, quality gate, sensor và production practices.

Bài kết Season 1 không giới thiệu thêm một API. Mục tiêu là gom các khái niệm nền tảng thành một tiêu chuẩn review trước khi bước sang Season 2 về control flow, governance, security, deployment và extensibility.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Cách dùng bài tổng kết này

Đừng cố ghi nhớ toàn bộ checklist. Hãy chọn một DAG thật và hỏi lần lượt: chạy lại có an toàn không, dữ liệu sai có bị chặn không, lỗi có tìm được nguyên nhân không, secret có được bảo vệ không, và thay đổi code có được kiểm thử không.

Với `daily_sales` của XómMart, một graph xanh chưa đủ. Finance còn cần biết bảng nào đã được xuất bản, dữ liệu thuộc ngày nào, có thể dựng lại ngày cũ hay không và ai xử lý khi dashboard trễ. “North Star” trong bài này đơn giản là một workflow mà đội ngũ dám vận hành lúc 2 giờ sáng.

![[Pasted image 20261214010302.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Hãy coi Ảnh 1 là màn hình đầu tiên của một ca trực: nó cho biết deployment đang khỏe hay có thành phần nào mất tín hiệu. Ảnh 2 gom các tiêu chí review vào một bản đồ; Ảnh 3 cho thấy một số guardrail được viết thẳng vào code.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Workflow semantics

Một DAG ok phải trả lời rõ:

- Trigger là time schedule, asset event hay manual operation?
    

- Mỗi DagRun đại diện cho data interval hoặc business event nào?
    

- Dependency nào là control dependency, dependency nào truyền metadata?
    

- Trigger rule ở điểm gom nhánh hoặc rẽ nhánh có phản ánh đúng điều kiện nghiệp vụ không?
    

- Backfill và retry có tạo cùng kết quả cuối không?
    

Nếu các câu trả lời này chỉ tồn tại trong đầu người viết DAG, hệ thống chưa dễ vận hành.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Data correctness

- Task ghi dữ liệu idempotent và atomic.
    

- Partition/key được lấy từ run context, không từ `now()`.
    

- Source uniqueness và late-data policy được định nghĩa.
    

- XCom chỉ mang metadata nhỏ; dataset nằm ở storage phù hợp.
    

- Quality gate chặn publish khi contract quan trọng bị vi phạm.
    

- Backfill có validation trước và sau khi chạy.
    

Orchestration state **_success_** chỉ cho biết task không raise lỗi theo code hiện tại; nó không tự chứng minh dữ liệu đúng về mặt nghiệp vụ.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Độ tin cậy và kiểm soát tài nguyên

- Retry chỉ áp dụng cho lỗi có khả năng tự hồi phục.
    

- Task có `execution_timeout`; sensor có tổng `timeout` phù hợp.
    

- Pools và concurrency bảo vệ warehouse/API.
    

- Mapping có giới hạn cardinality.
    

- Executor và queue phù hợp với isolation, latency và capacity.
    

- Triggerer được giám sát nếu dùng deferrable operators.
    

- Metadata DB, Scheduler, DAG Processor và API Server đều có metrics và capacity plan.
    

Một pipeline nhanh nhưng làm quá tải hệ thống dùng chung không phải pipeline đáng tin cậy.

----------------------------------------

####  ![4️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/td7/1/16/34_20e3.png) Bảo mật và khả năng vận hành

- Credential được resolve qua Connection/secrets backend.
    

- Service account tuân thủ least privilege và có rotation.
    

- Log không chứa secret hoặc dữ liệu nhạy cảm ngoài nhu cầu.
    

- Alert có context, severity, owner và runbook.
    

- Dashboard theo dõi success rate, duration, queue time, retry và freshness.
    

- Incident có quy trình data repair, không chỉ clear task rồi chạy lại.
    

----------------------------------------

####  ![5️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tf6/1/16/35_20e3.png) Software engineering cho DAG

- DAG authoring dùng public API `airflow.sdk` của Airflow 3 khi phù hợp.
    

- Provider và third-party dependencies được pin.
    

- Business logic được tách thành module/pure function có unit test.
    

- DAG file không thực hiện top-level network/database I/O.
    

- CI kiểm tra import, cấu trúc dependency, policy và unit test trong đúng image.
    

- Deployment có staging, approval, rollback và migration test.
    

- DAG bundle/versioning strategy bảo đảm code của run có thể truy vết.
    

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Capstone đề xuất

![[Pasted image 20261214010312.png]]

Hãy xây một pipeline nhỏ nhưng hoàn chỉnh:

- Ingest một partition theo data interval.
    

- Lưu raw data ở object storage hoặc warehouse.
    

- Transform bằng SQL/dbt.
    

- Chạy quality gate trước publish.
    

- Dùng Connection thay vì hardcode credential.
    

- Chứng minh retry/backfill không duplicate.
    

- Thêm timeout, pool và alert.
    

- Viết unit test và kiểm thử cấu trúc dependency.
    

- Viết runbook cho failure và backfill.
    

- Đo duration, queue time và freshness.
    

Một project như vậy không tự động chứng minh senior level hay production readiness ở mọi công ty. Nhưng nó tạo bằng chứng kỹ thuật cụ thể để thảo luận về design decisions và trade-offs.

----------------------------------------

#### Kết luận Season 1

Đích đến của một hệ thống Airflow tốt không phải DAG có nhiều task hay kiến trúc phức tạp. Đó là workflow có hành vi rõ ràng, cho cùng kết quả khi chạy lại, không dùng tài nguyên vô tội vạ, báo lỗi đủ để xử lý và cho phép triển khai thay đổi an toàn.

![[Pasted image 20261214010429.png]]

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Sang Season 2, bạn muốn đào sâu trước về control flow, observability hay security?