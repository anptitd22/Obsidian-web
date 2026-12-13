Hardcode username, password hoặc token trong DAG làm secret đi vào Git history, log và image build. Airflow cung cấp Connection và secrets backend để DAG tham chiếu cấu hình bằng một định danh ổn định thay vì mang credential trực tiếp.

----------------------------------------

####  ![🧭](https://static.xx.fbcdn.net/images/emoji.php/v9/tb0/1/16/1f9ed.png) Cách nhớ bằng ba vai trò

- **Connection** là hồ sơ kết nối có tên, ví dụ host, database và thông tin xác thực.
    

- **Hook** là đoạn tích hợp biết cách dùng Connection để nói chuyện với một hệ thống cụ thể.
    

- **Secrets backend** là nơi có thể lưu hoặc truy xuất secret bên ngoài metadata database.
    

Variable dùng cho cấu hình runtime không nhạy cảm. Nó không thay Connection và không phải cơ chế truyền output giữa task.

Ở **XómMart**, có thể coi `conn_id="warehouse"` như tên ổ khóa, không phải chiếc chìa khóa được dán vào source code. Ở local, tên đó có thể trỏ tới database thử nghiệm; ở production, nó trỏ tới warehouse thật và credential được lấy từ secrets backend.

![[Pasted image 20261214005312.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 1 là nơi platform team quản lý các Connection mà DAG chỉ gọi bằng `conn_id`. Điều đáng nhìn không phải mật khẩu, mà là ranh giới giữa tên kết nối trong code và credential của từng môi trường.  
> ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 2 vẽ đường đi của secret.  
> ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Ảnh 3 dùng `PostgresHook`.

----------------------------------------

####  ![❓](https://static.xx.fbcdn.net/images/emoji.php/v9/t4c/1/16/2753.png) Connection, Hook và Variable khác nhau như thế nào?

![[Pasted image 20261214005342.png]]

- **Connection**: cấu hình truy cập một external system, gồm connection type, host, login, password, schema và extras; DAG tham chiếu bằng `conn_id`.
    

- **Hook**: lớp integration cung cấp client hoặc các thao tác dùng lại cho một hệ thống; Hook resolve Connection và xử lý chi tiết kết nối.
    

- **Variable**: cấu hình key/value ở cấp installation; không nên dùng làm kênh truyền dữ liệu giữa task hoặc lưu state theo từng DagRun.
    

Trong Airflow 3, DAG authoring và task code nên dùng public interface. Provider-specific Hook vẫn đến từ package provider tương ứng.

----------------------------------------

####  ![1️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t7a/1/16/31_20e3.png) Đọc code dùng PostgresHook

![[Pasted image 20261214005353.png]]

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần DAG code.

Logic của code:

- Task chỉ biết `conn_id="warehouse"`; không biết password nằm ở đâu.
    

- `PostgresHook` lấy Connection và tạo database client theo provider implementation.
    

- Query trả về một scalar row count nhỏ, phù hợp để return qua XCom.
    

- Credential không được in ra log.
    

Trong code production, query nên được parameterize khi có input, có timeout phù hợp và dùng role với quyền tối thiểu cần thiết.

----------------------------------------

####  ![2️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/t99/1/16/32_20e3.png) Connection có thể được lưu ở đâu?

Airflow có thể resolve Connection/Variable từ:

- External secrets backend như Vault hoặc cloud secret manager.
    

- Environment variable.
    

- Metadata database.
    

Khi cấu hình external secrets backend, lookup order mặc định ưu tiên custom backend, sau đó environment variable và cuối cùng metadata DB. Nếu trùng key, giá trị đọc có thể đến từ backend ưu tiên trong khi thao tác ghi qua UI/API lại cập nhật metastore. Đây là lý do cần tránh key collision và quản lý source of truth rõ ràng.

UI chỉ hiển thị Connection/Variable lưu trong metadata DB; secret từ env hoặc external backend không nhất thiết xuất hiện trong UI.

----------------------------------------

####  ![3️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/tb8/1/16/33_20e3.png) Environment variable chỉ là một transport, không tự động an toàn

>  ![📷](https://static.xx.fbcdn.net/images/emoji.php/v9/t5d/1/16/1f4f7.png) Xem Ảnh 3, phần Local environment example.

`AIRFLOW_CONN_WAREHOUSE` minh họa cách seed Connection cho local/CI. Trong thực tế:

- Không commit URI có credential thật.
    

- Giới hạn process và user có thể đọc environment.
    

- Tránh in toàn bộ environment trong log.
    

- Rotate secret và thu hồi quyền khi nhân sự/hệ thống thay đổi.
    

- Dùng workload identity hoặc short-lived credential khi platform hỗ trợ.
    

----------------------------------------

####  ![4️⃣](https://static.xx.fbcdn.net/images/emoji.php/v9/td7/1/16/34_20e3.png) Best practices tối thiểu

- Mỗi environment có Connection riêng nhưng giữ cùng `conn_id` nếu semantics giống nhau.
    

- Áp dụng least privilege cho database/cloud role.
    

- Không dùng Variable để thay thế secrets backend một cách tùy tiện.
    

- Tránh `Variable.get()` hoặc network lookup ở top-level DAG code vì làm tăng parse-time I/O.
    

- Mask và không log password, token hoặc extras nhạy cảm.
    

- Pin provider version và kiểm thử connection behavior trong staging.
    

----------------------------------------

#### Kết luận

DAG nên gọi tên tài nguyên bằng `conn_id`; Hook/provider đảm nhiệm integration; secrets backend quản lý credential. Tách ba lớp này giúp rotate secret, phân quyền và deploy qua nhiều environment mà không sửa DAG code.

 ![👉](https://static.xx.fbcdn.net/images/emoji.php/v9/t51/1/16/1f449.png) Team bạn đang lưu Airflow secrets trong metadata DB, environment hay external secret manager?