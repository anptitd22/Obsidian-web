### 1. Khái niệm cốt lõi về Healing

- **Định nghĩa**: Healing là khả năng của MinIO AIStor nhằm khôi phục lại một đối tượng (object) bị hư hỏng, bị lỗi dữ liệu (corrupted) hoặc bị mất một phần.
- **Các nguyên nhân gây hư hại hoặc mất dữ liệu** bao gồm:
    - Sự cố hoặc lỗi ở cấp độ ổ đĩa (drive-level failure/errors).
    - Sự cố hoặc lỗi từ hệ điều hành (OS) hoặc hệ thống tệp (filesystem).
    - Hiện tượng suy hao/thoái hóa bit ngầm (**Bit rot**).

---

### 2. Mối quan hệ giữa Healing và Erasure Coding

Khả năng khôi phục một đối tượng phụ thuộc vào **ba yếu tố cốt lõi**:

1. **Tổng số ổ đĩa** trong Erasure Set chứa đối tượng.
2. **Số lượng ổ đĩa khả dụng** còn chứa các mảnh (shards/parts) nguyên vẹn của đối tượng.
3. **Cấu hình Parity** của Erasure Set đó.

- **Cách phân bổ Shard**:
    - Parity xác định số lượng shard phục hồi được tạo ra khi ghi một đối tượng.
    - **Số lượng shard dữ liệu (Data shards)** = **Kích thước Erasure Set** trừ đi **Parity**.
    - Các shard được phân bổ ngẫu nhiên trên các ổ đĩa trong set, đảm bảo không có ổ đĩa nào chỉ chứa riêng shard parity hay chỉ chứa shard dữ liệu.
- **Nguyên lý tái tạo**:
    - MinIO AIStor có thể sử dụng **bất kỳ shard dữ liệu hoặc shard parity nào** để tái tạo lại đối tượng, miễn là tổng số shard còn nguyên vẹn **tối thiểu bằng số lượng shard dữ liệu (Data shard count)** của Erasure Set.
    - Hệ thống sẽ vừa tái tạo/hàn gắn lại các shard bị thiếu hoặc hư hỏng, vừa trả dữ liệu đối tượng về cho ứng dụng client.

---

### 3. Thời điểm MinIO AIStor thực hiện Healing

#### A. Healing theo thời gian thực (On the fly) khi xử lý yêu cầu GET và HEAD

- **Kiểm tra tính toàn vẹn**: AIStor tự động kiểm tra tính nhất quán của các shard dữ liệu mỗi khi có thao tác **GET** hoặc **HEAD**. Đối với các bucket đã bật quản lý phiên bản (versioned buckets), thao tác kiểm tra này cũng được kích hoạt trong các lệnh **PUT**.
- **Quy trình phục vụ**:
    - Nếu toàn bộ shard dữ liệu đều nguyên vẹn: AIStor phục vụ đối tượng trực tiếp từ các shard dữ liệu mà **không cần kiểm tra** các shard parity tương ứng.
    - Nếu phát hiện shard dữ liệu bị mất hoặc hư hại: AIStor sẽ dùng các shard parity sẵn có để phục hồi đối tượng trước khi trả về cho client.
    - Nếu shard parity bị mất hoặc hư hỏng: Hệ thống cũng sẽ khôi phục lại shard parity đó, miễn là còn đủ các shard khác để phục vụ đối tượng.

#### B. Healing thông qua Object Scanner (Tiến trình quét nền)

- AIStor trang bị một trình quét đối tượng (**Object Scanner**) chạy ngầm để thực hiện nhiều tác vụ, trong đó có việc kiểm tra tính toàn vẹn và phục hồi các đối tượng bị hư hại.
- **Tần suất kiểm tra**: Ở mỗi lượt quét (scanning pass), hệ thống sử dụng mã băm (hash) của tên đối tượng để chọn ngẫu nhiên **1 trong mỗi 1.024 đối tượng** nhằm kiểm tra tính toàn vẹn.
- Nếu phát hiện đối tượng bị mất shard, hệ thống sẽ tự động phục hồi từ các shard còn lại.
- _Lưu ý về Bit rot_: Theo mặc định, Object Scanner **không** kiểm tra lỗi bit rot vì tác vụ này rất tốn tài nguyên tính toán và rủi ro xảy ra bit rot đồng thời trên nhiều ổ đĩa là rất thấp.
- _Cảnh báo vận hành_: Cần tham vấn ý kiến của các kỹ sư MinIO trước khi thực hiện kích hoạt tiến trình healing thủ công trên hệ thống.

---

### 4. Cơ chế xử lý ổ đĩa ngoại tuyến (Offline Drives)

_(Cơ chế này được bổ sung từ phiên bản `RELEASE.2025-08-05T18-07-08Z`)_

Hệ thống sẽ theo dõi thời gian một ổ đĩa bị offline. Nếu ổ đĩa bị ngoại tuyến **quá 48 giờ**, AIStor sẽ đánh giá xem Erasure Set chứa ổ đĩa đó có bị offline cùng lúc hay không:

- **Nếu cả Erasure Set và ổ đĩa đều offline trong cùng khoảng thời gian**: AIStor **sẽ không thực hiện healing**. Lý do là trong thời gian đó, không có yêu cầu PUT hoặc DELETE nào có thể được thực thi lên set này.
- **Nếu Erasure Set vẫn trực tuyến để nhận ghi mà chỉ riêng ổ đĩa bị offline**: AIStor sẽ tiến hành phục hồi các đối tượng trên ổ đĩa đó. Khi thời gian offline vượt quá 48 giờ, hệ thống sẽ coi ổ đĩa đó như **một ổ đĩa mới hoàn toàn (fresh drive)** và khôi phục lại toàn bộ đối tượng trên ổ.

---

### 5. Cơ chế bảo vệ chống thoái hóa bit (Bit Rot Protection)

- **Khái niệm Bit rot**: Là hiện tượng dữ liệu bị sai hỏng âm thầm (silent data corruption) do sự suy giảm điện tích hoặc định hướng từ tính trên phương tiện lưu trữ vật lý, gây ra bởi các sự cố như sụt áp tức thời hoặc tia vũ trụ làm đảo bit mà không kích hoạt cảnh báo phần cứng.
- **Thuật toán HighwayHash**:
    - MinIO AIStor tích hợp thuật toán **HighwayHash** được tối ưu hóa để phát hiện và khắc phục các đối tượng bị lỗi dữ liệu ngay trong quá trình xử lý.
    - Tính toàn vẹn được bảo đảm xuyên suốt (end-to-end): Tính mã băm khi **GHI (WRITE)** và xác thực lại khi **ĐỌC (READ)** từ ứng dụng, qua đường truyền mạng, vào bộ nhớ và ổ đĩa. Quá trình này được thiết kế để có tốc độ rất cao, hầu như không làm tăng tải thời gian đọc.

---

### 6. Giám sát & Lệnh kiểm tra hữu ích

- **Theo dõi trạng thái Healing**: MinIO AIStor cung cấp các số liệu đo lường (metrics) phục hồi qua endpoint giám sát `/cluster/erasure-set`.
- **Xem trạng thái chi tiết các shard của một đối tượng**:
    
    - Sử dụng lệnh `mc admin object info` để tóm tắt trạng thái của toàn bộ các shard (parts) của đối tượng trên đĩa, bao gồm các shard bị thiếu hoặc hư hại.
    - Thêm cờ `--bitrot` để yêu cầu kiểm tra toàn diện lỗi bit rot trên đối tượng cụ thể:
    
    ```
    mc admin object info --bitrot <alias>/<bucket>/<object>
    ```
    