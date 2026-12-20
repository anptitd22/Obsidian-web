**Bảng băm (hash table)** là một cấu trúc dữ liệu giúp **tìm kiếm cực nhanh**. Bạn đưa vào một "khóa" (key) và gần như lấy ngay được giá trị tương ứng, không cần duyệt từng phần tử.

![[Pasted image 20261219021510.png]]

### Hình dung đời thường

Một tủ đồ có 10 ngăn, đánh số 0 đến 9. Quy tắc cất đồ là: lấy **chữ số cuối của mã khách hàng** để biết cất vào ngăn nào.

- Khách mã `1023` thì cất vào ngăn **3**.
- Khách mã `5587` thì cất vào ngăn **7**.

Khi cần tìm khách `1023`, bạn không phải lục cả tủ mà mở thẳng ngăn 3.

Quy tắc "lấy chữ số cuối" ở đây chính là **hàm băm (hash function)**: một công thức biến key thành **vị trí lưu trữ**.

### Các thành phần

|Khái niệm|Ý nghĩa|
|---|---|
|**Key**|Giá trị dùng để tìm, ví dụ `user_id`|
|**Hàm băm**|Công thức biến key thành số thứ tự ngăn (bucket)|
|**Bucket**|Ngăn chứa dữ liệu|
|**Va chạm (collision)**|Hai key khác nhau rơi vào cùng một ngăn, ví dụ `1023` và `4443`. Khi đó ngăn chứa nhiều phần tử và phải so sánh thêm để tìm đúng key|

**Ưu điểm:** tìm kiếm trung bình chỉ mất **O(1)**, tức gần như tức thì, dù bảng có hàng triệu dòng.  
**Nhược điểm:** phải **nằm trong bộ nhớ (RAM)** mới nhanh, và tốn RAM theo kích thước dữ liệu.

