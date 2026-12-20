### 1. Tổng quan Cost-Based Optimizations (CBO) trong Trino

- **Nguyên lý hoạt động:** Trino dựa vào thông tin thống kê bảng (**Table statistics** như số dòng, kích thước dữ liệu, số giá trị phân biệt... do connector cung cấp) để ước lượng chi phí CPU, RAM và lưu lượng mạng cho từng phương án thực thi, từ đó tự động chọn kế hoạch tối ưu nhất.
    
- **Điều kiện tiên quyết:** Connector kết nối tới nguồn dữ liệu phải hỗ trợ cung cấp Table statistics (và cần chạy `ANALYZE` định kỳ để thống kê luôn chính xác).
    

### 2. Join Enumeration (Tự động sắp xếp thứ tự Join)

- **Vấn đề:** Trong một câu truy vấn có nhiều phép `JOIN`, thứ tự thực hiện ảnh hưởng trực tiếp tới hiệu năng. Nếu phép join tạo ra tập kết quả trung gian khổng lồ bị chạy quá sớm, toàn bộ các bước xử lý phía sau đều phải gánh lượng dữ liệu này, làm tăng thời gian chạy và tiêu tốn tài nguyên mạng/RAM.
    
- **Giải pháp:** CBO tính toán chi phí cho các hoán vị thứ tự join khác nhau và chọn thứ tự tạo ra ít dữ liệu trung gian nhất, đồng thời tự quyết định bảng nào đóng vai trò **Build side** và bảng nào làm **Probe side**.
	- **Build side**: bảng dùng để **xây hash table** trong RAM (nên là bảng nhỏ).
	- **Probe side**: bảng được **duyệt từng dòng**; mỗi dòng sẽ tra vào hash table để tìm dòng khớp (nên là bảng lớn).

- **Cấu hình (`optimizer.join-reordering-strategy` hoặc session `join_reordering_strategy`):**
    
    - `AUTOMATIC` _(Mặc định)_: Kích hoạt tối ưu thứ tự join tự động hoàn toàn. Nếu bảng thiếu statistics hoặc không tính được chi phí, Trino tự động lùi về chế độ `ELIMINATE_CROSS_JOINS`.
        
    - `ELIMINATE_CROSS_JOINS`: Chỉ sắp xếp lại để loại bỏ các phép nhân chéo (cross join) không cần thiết.
        
    - `NONE`: Tắt tối ưu, chạy theo đúng thứ tự viết trong câu SQL (_Syntactic join order_).
        

### 3. Join Distribution Selection (Chọn chiến lược phân phối Join)

Trino thực hiện phép Join bằng thuật toán **Hash Join**, chia dữ liệu giữa các Worker theo một trong hai chiến lược:

| **Tiêu chí**         | **Broadcast Join (BROADCAST)**                                                                                                     | **Partitioned Join (PARTITIONED)**                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Cơ chế phân phối** | Nhân bản (_replicate_) **toàn bộ** bảng Build side tới tất cả Worker node; mỗi node dựng một bảng băm (hash table) giống hệt nhau. | Băm (_hash_) khóa join của **cả hai bảng** và chia lại qua mạng; mỗi node chỉ giữ và dựng hash table cho một phần dữ liệu. |
| **Ưu điểm**          | Rất nhanh khi bảng Build nhỏ hơn nhiều so với bảng Probe (không tốn băng thông mạng xáo trộn bảng lớn).                            | Xử lý được các phép join cực lớn vì dữ liệu được chia đều vào **tổng RAM phân tán của toàn cụm**.                          |
| **Nhược điểm**       | Toàn bộ bảng Build (sau khi lọc) phải nằm vừa trong RAM của **từng node đơn lẻ**.                                                  | Chậm hơn Broadcast do tốn chi phí truyền mạng cả hai bảng để phân mảnh lại.                                                |

>_Trong một node:_ `hash(key) & (2^k − 1)`, với 2^k ≥ số dòng build side.
>_Giữa các node:_  `hash(key) % số node`  (shuffle) ->  `hash(key) % số_partition`.

- **Cấu hình (`join-distribution-type` hoặc session `join_distribution_type`):**
    
    - `AUTOMATIC` _(Mặc định)_: CBO tự quyết định dùng `BROADCAST` hay `PARTITIONED` cho từng phép join riêng lẻ.
        
    - `BROADCAST`: Ép toàn bộ các phép join dùng Broadcast.
        
    - `PARTITIONED`: Ép toàn bộ các phép join dùng Partitioned. 
        
- **Giới hạn kích thước bảng Broadcast (`join-max-broadcast-table-size` / session `join_max_broadcast_table_size`):**
    
    - Mặc định giới hạn ở mức **100MB**.
        
    - Ngưỡng trần này giúp bảo vệ cluster khỏi lỗi tràn bộ nhớ (OOM) và duy trì khả năng chạy nhiều query đồng thời trong trường hợp CBO ước tính sai kích thước thực tế của bảng.
        

### 4. Mẹo tối ưu khi không có CBO (Syntactic Join Order)

- Khi tắt CBO hoặc connector không có Table statistics, Trino chạy đúng theo thứ tự cú pháp từ phải sang trái: nạp bảng **ngoài cùng bên phải** vào RAM làm Build side, stream bảng liền kề qua làm Probe side, sau đó giữ kết quả trung gian vừa join trong RAM làm Build side cho bước tiếp theo.
    
- **Quy tắc viết SQL thủ công:** Sắp xếp các bảng từ trái sang phải theo thứ tự kích thước **từ LỚN đến NHỎ** (`large_table` $\rightarrow$ `medium_table` $\rightarrow$ `small_table`) để các bảng nhỏ luôn nằm ở phía bên phải (Build side), giúp giảm thiểu lượng RAM cần nạp. _(Lưu ý: Đây là đặc điểm triển khai nội bộ của Trino chứ không phải tính năng cam kết cố định, nên có thể thay đổi ở các phiên bản sau)._

```sql
SELECT
  *
FROM
  large_table l
  LEFT JOIN medium_table m ON l.user_id = m.user_id
  LEFT JOIN small_table s ON s.user_id = l.user_id
```