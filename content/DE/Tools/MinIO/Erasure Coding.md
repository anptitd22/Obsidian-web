### 1. Khái niệm cốt lõi & Erasure Set

![[Pasted image 20261204004442.png]]

- **Erasure Coding (EC)**: Là cơ chế được MinIO AIStor sử dụng nhằm cung cấp tính sẵn sàng cao và dự phòng dữ liệu dựa trên thuật toán **Reed-Solomon**.
- **Erasure Set (Tập hợp mã hóa xóa)**:
    - AIStor nhóm các ổ đĩa trong từng server pool thành một hoặc nhiều erasure set có cùng kích thước.
    - **Kích thước mặc định**: Mỗi erasure set chứa từ **2 đến 16 ổ đĩa**.
    - **Mở rộng (từ bản `RELEASE.2026-02-02T23-40-11Z` trở đi)**: Có thể cấu hình tối đa lên đến **32 ổ đĩa** cho mỗi set thông qua biến môi trường `MINIO_ERASURE_SET_DRIVE_COUNT`.
    - **Tính bất biến**: MinIO AIStor tự động xác định số lượng và kích thước tối ưu của các erasure set khi khởi tạo server pool và thiết lập này **không thể thay đổi về sau**.
    - **Khuyến nghị thiết kế cụm**: Nên sử dụng số lượng node chẵn và số ổ đĩa trên mỗi node là số chẵn để việc phân bổ ổ đĩa và tính toán cấu trúc dễ dàng hơn.

---

### 2. Phân chia Shard (Data & Parity) và Công thức tính

![[Pasted image 20261204004456.png]]

Khi thực hiện ghi dữ liệu, đối tượng sẽ được chia thành hai loại mảnh (shards/parts) trải đều trên các ổ đĩa thuộc erasure set:

- **Data shards (K)**: Chứa một phần nội dung thực tế của đối tượng.
- **Parity shards (M)**: Chứa thông tin biểu diễn toán học dùng để tái tạo lại các Data shards khi gặp sự cố.

**Công thức tổng quát:** N = K + M}

- \(N\): Kích thước erasure set (tổng số ổ đĩa trong set).
    
- \(K\): Số shard dữ liệu (Data).
    
- \(M\): Số shard dự phòng (Parity).
    
- **Giới hạn Parity**: Giá trị \(M\) (ký hiệu là `EC:M`) có thể được cấu hình từ **0 đến tối đa \(1/2\) kích thước erasure set** (tức \(M <= N/2\)).
    
- **Độ bền theo thời gian**: Các đối tượng đã được ghi với mức parity trước đó sẽ **không tự động cập nhật** nếu sau này bạn thay đổi cấu hình parity của hệ thống.
    

---

### 3. Cấu hình Parity & Môi trường Production

![[Pasted image 20261204004519.png]]

- **Quy tắc cho môi trường Production**: Bắt buộc phải sử dụng mức parity từ **`EC:3` trở lên**.
- **Lý do**: Nếu parity thấp hơn 3 (kể cả giá trị mặc định cho các set \(<= 5\) ổ đĩa), các sự cố thông thường như thay thế ổ đĩa hoặc bảo trì node sẽ chỉ để lại tối đa **1 shard dự phòng**, không đủ an toàn trước các rủi ro phát sinh tiếp theo. Các mức thấp chỉ phù hợp cho dev/test.

---

### 4. Quorum trong Đọc và Ghi (Read & Write Quorum)

| Mức Parity ($M$)          | Số shard Data ($K$) | Read Quorum (Tối thiểu để ĐỌC) | Write Quorum (Tối thiểu để GHI) | Số ổ đĩa tối đa cho phép chết đồng thời mà vẫn ĐỌC/GHI được |
| ------------------------- | ------------------- | ------------------------------ | ------------------------------- | ----------------------------------------------------------- |
| **EC:4** _(Mặc định)_     | 12                  | **12** ($K$)                   | **12** ($K$)                    | **4 ổ**                                                     |
| **EC:6**                  | 10                  | **10** ($K$)                   | **10** ($K$)                    | **6 ổ**                                                     |
| **EC:8** _(Bằng_ $N/2$_)_ | 8                   | **8** ($K$)                    | **9** ($K + 1$)                 | **8 ổ** (với Đọc) / **7 ổ** (với Ghi)                       |


#### A. Read Quorum (Điều kiện đọc thành công)

![[Pasted image 20261204004536.png]]

- **Quy tắc**: Cần tối thiểu **\(K\) shards bất kỳ** (không phân biệt là Data hay Parity) còn đọc được để có thể tái tạo lại đối tượng hoàn chỉnh.
- Do đó, erasure set phải có ít nhất \(K\) ổ đĩa khỏe mạnh để phục vụ tác vụ đọc.
- Nếu mất Read Quorum (\(< K\) shards), AIStor không thể tự tái tạo lại đối tượng (có thể cần khắc phục qua các giải pháp khác như tái đồng bộ từ bản sao replication).

Ví dụ thực tế về Read Quorum:

- **Mô hình**: Cụm gồm **8 node**, mỗi node có **2 ổ đĩa** $\rightarrow$ Tổng cộng $N = 16$ **ổ đĩa** gom thành 1 Erasure Set.
- **Cấu hình**: Parity **EC:4** ($M = 4$) $\rightarrow$ Số shard dữ liệu K = 16 - 4 = 12. Read Quorum ở đây là K = 12.
- **Kịch bản sự cố**:
    - Giả sử có **2 node bị sập hoàn toàn** (mất $2 \times 2 = 4$ ổ đĩa).
    - Cụm chỉ còn lại **12 ổ đĩa trực tuyến**.
    - **Kết quả**: Vì vẫn còn đúng $12$ shards khả dụng ($= K$), **Read Quorum được thỏa mãn**. AIStor đọc các shard còn lại và tái tạo thành công đối tượng trả về cho client.

#### B. Write Quorum (Điều kiện ghi thành công)

![[Pasted image 20261204004630.png]]

- **Quy tắc chung**: Cần tối thiểu **\(K\) ổ đĩa trực tuyến**.
- **Quy trình ghi của AIStor**:
    1. Luôn cố gắng ghi toàn bộ \(N\) shards đồng thời lên tất cả các ổ đĩa trong set (chứ không chỉ ghi \(K\) ổ).
    2. \(K\) chỉ đóng vai trò là **ngưỡng xác nhận thành công** (success threshold).
    3. AIStor chỉ trả về kết quả thành công cho client khi có tối thiểu \(K\) ổ đĩa phản hồi ghi thành công.

Ví dụ thực tế về Write Quorum cơ bản:

- **Ví dụ 1 (Set 16 ổ, EC:4)**:
    - $N = 16$, M = 4 -> K = 12. Ngưỡng ghi thành công là **12 ổ**.
    - Khi client gửi lệnh PUT, AIStor cố gắng ghi đồng thời lên cả **16 ổ đĩa**.
    - Hệ thống có thể chấp nhận tối đa **4 ổ đĩa bị lỗi/timeout** ($16 - 12 = 4$). Miễn là có ít nhất 12 ổ ghi thành công, client sẽ nhận được phản hồi thành công67.
- **Ví dụ 2 (Set 12 ổ, EC:3)**:
    - $N = 12$, $M = 3 \rightarrow K = 9$.
    - AIStor phân bổ ghi lên toàn bộ **12 ổ đĩa** và yêu cầu tối thiểu **9 ổ đĩa xác nhận thành công**.

#### C. Trường hợp đặc biệt chống Split-Brain (\(M = N/2\))

![[Pasted image 20261204004657.png]]

- Khi cấu hình mức parity đạt cực đại (bằng đúng \(1/2\) kích thước set, tức \(M = K\) hay \(N/2\)):
    - **Read Quorum**: Vẫn là **\(K\)**.
    - **Write Quorum**: Bắt buộc phải là **\(K + 1\)**.
- **Ý nghĩa**: Ngăn chặn triệt để hiện tượng **Split-Brain** (não phân đôi). Nếu mạng bị đứt gãy cô lập cụm làm 2 nửa bằng nhau (mỗi bên \(N/2\) ổ), quy tắc \(K+1\) đảm bảo không bên nào ghi đè được cùng một đối tượng. Khi đó, hệ thống duy trì phục vụ việc đọc và từ chối ghi cho đến khi khôi phục đủ ổ đĩa.

Ví dụ thực tế về Split-Brain:

- **Mô hình**: Cụm 8 node, mỗi node 2 ổ đĩa $\rightarrow N = 16$ ổ đĩa.
- **Cấu hình cực đại**: **EC:8** ($M = 8$, $K = 8$).
    - **Read Quorum** = $K = \mathbf{8}$.
    - **Write Quorum** = $K + 1 = \mathbf{9}$.
- **Kịch bản mạng bị chia cắt**:
    - Một sự cố mạng tạm thời khiến 4 node bị cô lập hoàn toàn khỏi 4 node còn lại (mỗi bên giữ đúng 8 ổ đĩa).
    - **Tác vụ ĐỌC (GET)**: Thành công! Mỗi bên vẫn còn 8 ổ đĩa trực tuyến, đáp ứng đủ Read Quorum ($K = 8$), AIStor tiếp tục phục vụ các yêu cầu đọc.
    - **Tác vụ GHI (PUT)**: Thất bại! Cả hai bên đều chỉ có 8 ổ đĩa, không bên nào đạt được ngưỡng $K + 1 = 9$ ổ đĩa. AIStor sẽ từ chối toàn bộ lệnh ghi cho đến khi sự cố mạng được khắc phục và có đủ 9 ổ đĩa trực tuyến.

---

### 5. Cơ chế nâng cấp Parity tự động (Parity Upgrade)

![[Pasted image 20261204004740.png]]

- **Hành vi mặc định**: Khi có ổ đĩa bị offline tại thời điểm client thực hiện ghi (PUT), AIStor sẽ **tự động tăng mức parity lên 1 cho mỗi ổ đĩa bị thiếu** và lưu thông tin parity nâng cấp này vào metadata của đối tượng.
    - _Ví dụ_: Set 16 ổ đĩa cấu hình `EC:4`, nếu có 2 ổ đĩa bị offline, đối tượng sẽ được ghi tạm với mức `EC:6`.
- **Mục đích**: Đảm bảo dữ liệu mới ghi trong giai đoạn sự cố vẫn có mức độ an toàn tương đương khi cụm hoạt động bình thường.
- **Kiểm soát dung lượng**: Giới hạn bởi cấu hình `MINIO_ERASURE_PARITY_UPGRADE_BUDGET` (mặc định cho phép tối đa 1% dung lượng của erasure set cho mỗi đợt sự cố) và có thể điều chỉnh qua `MINIO_ERASURE_PARITY_FAILURE`.

---

### 6. Khả năng tự phục hồi (Healing)

- Chỉ cần đối tượng duy trì đủ **Read Quorum** (\(>= K\) shards lành lặn), AIStor có thể sử dụng bất kỳ shard dữ liệu hoặc parity nào còn sống để tính toán và khôi phục (heal) lại các shard bị mất hoặc hư hỏng trên các ổ đĩa mới.

---

### 7. Phân bổ Failure Domains & Đánh đổi Dung lượng

#### A. Phân bổ Failure Domains (Spread Zones trên Kubernetes)

- Trên Kubernetes, có thể cấu hình **Spread Zones** để phân chia các shard của erasure set trải đều qua các vùng chịu lỗi độc lập (như các rack hoặc Availability Zones) theo cơ chế round-robin.
- Giúp bảo vệ dữ liệu an toàn ngay cả khi gặp sự cố toàn bộ một Zone.

#### B. Bảng so sánh hiệu quả dung lượng và Quorum (Ví dụ: Set 16 ổ đĩa x 1TB = 16TB)

|Mức Parity (\(M\))|Dung lượng khả dụng|Tỷ lệ sử dụng|Số ổ đĩa tối thiểu để ĐỌC|Số ổ đĩa tối thiểu để GHI|Khả năng chịu lỗi ổ đĩa|
|:--|:-:|:-:|:-:|:-:|:-:|
|**EC:4** _(Mặc định)_|12 TB|75.0%|12|12|4 ổ|
|**EC:6**|10 TB|62.5%|10|10|6 ổ|
|**EC:8** _(Cực đại - \(N/2\))_|8 TB|50.0%|8|9 _(Quy tắc \(K+1\))_|8 ổ|

---

### 8. Lệnh kiểm tra chi tiết shard của đối tượng

- Bạn có thể dùng công cụ dòng lệnh **AIStor Client** với cú pháp:
    
    ```
    mc admin object info <alias>/<bucket>/<object>
    ```
    
    Lệnh này sẽ liệt kê trạng thái của từng shard (part) của đối tượng trên đĩa, bao gồm: **Part number, Pool number, Node, Erasure set, Drive, Filename và Size**.