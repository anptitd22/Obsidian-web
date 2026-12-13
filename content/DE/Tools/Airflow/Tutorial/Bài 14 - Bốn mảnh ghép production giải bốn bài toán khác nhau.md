Một DAG chạy thành công trên laptop mới chỉ chứng minh code chạy được trong một môi trường cụ thể. Để sẵn sàng cho production, ta còn phải biết task chạy ở đâu, tài nguyên được giới hạn thế nào, lỗi có chạy lại an toàn không, ai nhận cảnh báo và thay đổi được triển khai ra sao.

Bài này kết nối bốn mảnh ghép: chọn Executor, mở rộng task ở runtime, scheduling theo data asset và kiểm thử DAG trong CI.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Đây là bản đồ, không phải bốn tính năng giống nhau

- Executor trả lời task được gửi đi chạy bằng cơ chế nào.
    

- Dynamic Task Mapping tạo số task ở runtime từ dữ liệu đầu vào.
    

- Asset scheduling kích hoạt workflow khi một đơn vị dữ liệu được cập nhật.
    

- Testing kiểm tra DAG có load được, cấu trúc dependency đúng và logic có thể chạy an toàn.
    

Mỗi khái niệm giải một bài toán khác. Executor không sửa được dependency sai; Dynamic Task Mapping cũng không nên bị dùng để tạo cấu trúc task thay đổi tùy tiện.

Trong một ngày bình thường, XómMart chỉ nạp ba bảng và LocalExecutor có thể chạy ổn. Đến đợt backfill 180 ngày, hàng trăm task cùng tranh warehouse. Vấn đề không chỉ là đổi sang KubernetesExecutor: đội ngũ còn phải giới hạn mapping, đặt pool, kiểm thử DAG và bảo đảm mỗi lần chạy lại không ghi trùng.

![[Pasted image 20261214010100.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 cho thấy Asset View mà đội dữ liệu có thể dùng để theo dõi một đơn vị dữ liệu đã được cập nhật và được DAG nào tiêu thụ. Ảnh 2 gom bốn mối quan tâm production vào một bản đồ; Ảnh 3–5 lần lượt là Mapping, Asset scheduling và CI tests.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Chọn Executor theo workload, không theo maturity ladder

![[Pasted image 20261214010114.png]]

Executor nằm trong Scheduler và quyết định cách submit task:

- LocalExecutor: chạy task process trên scheduler host. Đơn giản và latency thấp; có thể phù hợp dev hoặc single-machine deployment, nhưng chia sẻ tài nguyên với control-plane host và không scale ngang như worker pool.
    

- CeleryExecutor: submit task qua broker đến persistent workers. Phù hợp steady workload và queue routing; đổi lại phải vận hành broker, result backend, workers và autoscaling policy.
    

- KubernetesExecutor: tạo pod cho từng task. Isolation và resource request/limit rõ ràng; đổi lại có pod startup latency và độ phức tạp Kubernetes.
    

Không có lộ trình bắt buộc Local → Celery → Kubernetes. Tiêu chí chọn gồm isolation, startup latency, workload duration, elasticity, hạ tầng sẵn có, queueing model, kỹ năng vận hành và cost.

Airflow 3 còn hỗ trợ cấu hình executor theo task/DAG trong các mô hình được deployment cho phép. Điều này không loại bỏ nhu cầu kiểm soát compatibility và capacity giữa các execution environments.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Dynamic Task Mapping

![[Pasted image 20261214010123.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3: Dynamic Task Mapping.

Logic của code:

- `list_tables()` tạo danh sách ở runtime.
    

- `load.expand(...)` yêu cầu Scheduler tạo một mapped TaskInstance cho mỗi phần tử.
    

- Số task không cần biết trước khi parse DAG.
    

Mapping khác vòng `for` ở top-level DAG code: vòng `for` tạo task khi parse; mapping mở rộng task dựa trên upstream output ở runtime.

Các giới hạn cần đặt:

- Kích thước input và số mapped tasks tối đa.
    

- Pool/concurrency để không tạo “thundering herd” lên database/API.
    

- Xử lý partial failure và reduce step.
    

- Không truyền dataset lớn làm mapping input qua XCom.
    

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Asset-aware scheduling

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 4: Asset producer và consumer.

Logic của code:

- Producer task khai báo `outlets=[sales]`.
    

- Khi producer task thành công, Airflow ghi nhận asset update.
    

- Consumer DAG có `schedule=[sales]` và được tạo run dựa trên update event đó.
    

Asset scheduling biểu diễn data dependency tốt hơn sensor khi event đã nằm trong Airflow. Tuy nhiên, URI chỉ là định danh logic; Airflow không tự kiểm tra nội dung S3 object. External producer cần integration/watcher tương thích nếu muốn tạo asset event đáng tin cậy.

----------------------------------------

####  ![4️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/td7/1/16/34_20e3.png) Testing DAG trong CI

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 5.

Hai lớp kiểm tra trong ảnh:

- CLI kiểm tra import errors trong đúng Airflow image/dependency set.
    

- Pytest kiểm tra task IDs và dependency quan trọng của DAG object.
    

Một test strategy đầy đủ hơn nên có:

- Unit test cho pure business logic tách khỏi Airflow.
    

- DAG parse/import test.
    

- Topology và policy assertions.
    

- `dag.test()` hoặc `airflow dags test` cho local simulated run phù hợp.
    

- Integration/system tests với external services trong staging.
    

- Migration test khi nâng Airflow/provider/database schema.
    

Parse test chỉ là sàn tối thiểu; nó không chứng minh credentials, network, SQL và side effects sẽ hoạt động trong production.

----------------------------------------

####  ![5️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tf6/1/16/35_20e3.png) Production checklist

- Idempotency và atomic writes cho retry/backfill.
    

- Retry có giới hạn, exponential backoff khi phù hợp và phân loại lỗi retryable.
    

- `execution_timeout` cho task; sensor có thêm `timeout` cho tổng thời gian chờ.
    

- Pools, concurrency và queue routing để bảo vệ external systems.
    

- Centralized logs, metrics, tracing/lineage khi cần và alert có owner.
    

- Connection/secrets backend, least privilege và secret rotation.
    

- DAG code module hóa; tránh top-level I/O và import nặng.
    

- Version pinning, CI/CD, staged rollout và rollback plan.
    

- Runbook cho backfill, incident và data repair.
    

- Capacity planning cho metadata DB, Scheduler, DAG Processor, API Server, workers và Triggerer.
    

SLA feature của Airflow 2 đã bị loại bỏ trong Airflow 3. Deadline Alerts được đưa vào từ 3.1 nhưng vẫn là experimental trong tài liệu 3.3. Nếu dùng, cần pin phiên bản, kiểm thử callback và có external monitoring cho cam kết nghiệp vụ quan trọng.

----------------------------------------

#### Kết luận

Không có một Executor nào tự biến DAG thành hệ thống production. Kết quả đó đến từ cách thực thi phù hợp, giới hạn tài nguyên, dữ liệu đúng, khả năng quan sát, bảo mật, kiểm thử và một quy trình vận hành có thể lặp lại.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Nếu chỉ được cải thiện một điểm trong hệ thống Airflow hiện tại, bạn sẽ chọn kiểm thử, khả năng quan sát hay kiểm soát tài nguyên?