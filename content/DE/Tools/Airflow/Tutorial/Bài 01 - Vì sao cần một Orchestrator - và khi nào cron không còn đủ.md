
> Khi pipeline chỉ có một lệnh chạy mỗi đêm, cron thường là lựa chọn hợp lý. Khi pipeline phát triển thành nhiều bước có quan hệ phụ thuộc, cần retry, chạy bù dữ liệu và theo dõi trạng thái, bài toán không còn đơn thuần là chạy đúng giờ. Lúc đó, chúng ta cần một hệ thống điều phối workflow.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Orchestration là gì?

![[Pasted image 20261214003039.png]]

> Orchestration là quá trình điều phối vòng đời của một workflow: xác định khi nào một công việc đủ điều kiện chạy, thứ tự phụ thuộc giữa các bước, chính sách retry, trạng thái thực thi và cách quan sát toàn bộ chuỗi xử lý.

Hai lớp trách nhiệm cần phân biệt:

- **Control plane**: quyết định chạy công việc nào, vào thời điểm nào và sau công việc nào. Airflow chủ yếu đảm nhiệm vai trò này.
    

- **Data plane**: nơi dữ liệu được đọc, ghi và biến đổi, chẳng hạn warehouse, lakehouse, Spark hoặc dbt chạy SQL trên warehouse.
    

Airflow task vẫn có thể thực thi Python hoặc lệnh hệ thống trên task runtime. Tuy nhiên, với workload nặng, thiết kế phổ biến là để Airflow điều phối và giao phần compute cho hệ thống chuyên dụng. Cách tách này giúp kiểm soát tài nguyên, mở rộng và vận hành dễ hơn.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Vì sao cron đủ cho một job nhưng khó quản lý một workflow lớn?

Primitive cốt lõi của cron là: “đến thời điểm X thì chạy lệnh Y”. Cron không sai và cũng không chỉ dùng cho môi trường nhỏ; nó phù hợp khi job độc lập, failure handling đơn giản và không cần lịch sử trạng thái ở mức workflow.

Khi số bước tăng lên, đội ngũ phải tự xây thêm:

- **Dependency**: bước tạo mart chỉ chạy sau khi bước nạp raw thành công.
    

- **Retry**: lỗi tạm thời từ API hoặc database cần retry có giới hạn và có backoff.
    

- **Backfill**: chạy lại một khoảng thời gian trong quá khứ mà không tạo dữ liệu trùng.
    

- **State**: biết task nào đang chạy, thất bại, bị bỏ qua hoặc đã thành công.
    

- **Observability**: xem log, thời lượng, lịch sử và điểm nghẽn của toàn pipeline.
    

Airflow cung cấp các workflow semantics này thông qua DAG, DagRun và TaskInstance. Giá trị của Airflow nằm ở khả năng quản lý trạng thái và quan hệ phụ thuộc, không chỉ ở việc thay thế một biểu thức cron.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Một DAG TaskFlow tối thiểu trong Airflow 3

![[Pasted image 20261214003259.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3: code DAG `daily_elt` được viết bằng public API `airflow.sdk` của Airflow 3.

**Logic của ví dụ:**

- `@dag` định nghĩa cấu trúc workflow và lịch chạy hằng ngày.
    

- `extract()` lấy `data_interval_start` từ execution context để tạo đường dẫn partition ổn định theo kỳ dữ liệu.
    

- `load_raw()` nhận đường dẫn, mô phỏng việc nạp file vào bảng raw và chỉ trả về metadata nhỏ là tên relation.
    

- `dbt_build()` nhận relation đầu vào để xây lớp marts.
    

- Biểu thức `dbt_build(load_raw(extract()))` tạo cả luồng dữ liệu qua XComArg và dependency `extract → load_raw → dbt_build`.
    

>  ![⚠️](https://static.xx.fbcdn.net/images/emoji.php/v9/tdc/1/16/26a0.png) **LƯU Ý**: Đây là code minh họa semantics của DAG, không phải một pipeline production hoàn chỉnh. Trong hệ thống thật, phần nạp dữ liệu và chạy dbt nên dùng provider Operator, Hook hoặc dịch vụ compute phù hợp; đồng thời bổ sung timeout, retry, logging và kiểm thử.

----------------------------------------

####  ![🆚](https://static.xx.fbcdn.net/images/emoji.php/v9/td1/1/16/1f19a.png) So sánh nhanh: cron, Airflow, Dagster và Prefect

![[Pasted image 20261214003102.png]]

- **cron**: phù hợp với job nhỏ, độc lập và chạy theo thời gian; workflow state, backfill và dependency cần được bổ sung bằng công cụ hoặc code khác.
    

- **Airflow**: phù hợp với batch/data workflow có lịch, dependency và nhu cầu quan sát tập trung; đổi lại phải vận hành metadata database và execution environment.
    

- **Dagster**: tập trung mạnh vào software-defined assets, partitions và developer tooling; phù hợp khi data asset là trung tâm thiết kế.
    

- **Prefect**: cung cấp mô hình flow Python linh hoạt và nhiều lựa chọn deployment; trade-off phụ thuộc phiên bản, hạ tầng và cách vận hành.
    

Không có công cụ win trong mọi bối cảnh. Hãy đánh giá workload, yêu cầu độ tin cậy, kỹ năng đội ngũ, hệ sinh thái tích hợp và tổng chi phí vận hành.

----------------------------------------

#### Kết luận

> Orchestration không chỉ là chạy job theo giờ. Nó bao gồm dependency, state, retry, backfill và observability. Cron vẫn hữu ích cho bài toán đơn giản; Airflow trở nên phù hợp khi workflow cần các semantics và khả năng vận hành ở quy mô lớn hơn.
