### 1. Pushdown trong Trino là gì?

- **Bản chất:** Thay vì kéo toàn bộ dữ liệu thô từ database hoặc storage về Trino rồi mới lọc và tính toán, Trino đẩy (_push down_) các thao tác xử lý xuống cho hệ thống nguồn thực hiện trước.
    
- **Lợi ích chính:**
    
    - Tăng tốc độ thực thi query tổng thể.
        
    - Giảm đáng kể lưu lượng mạng (_network traffic_) giữa Trino và nguồn dữ liệu.
        
    - Giảm tải cho hệ thống lưu trữ/database nguồn, giúp tiết kiệm chi phí hạ tầng.
        
- **Nguyên tắc vàng khi đọc `EXPLAIN`:** Kế hoạch `EXPLAIN` chỉ hiển thị những việc mà **bản thân Trino phải làm**. Do đó, nếu một toán tử (như `ScanFilterProject`, `Aggregate`, `Join`, hay `TopN`) biến mất khỏi plan hoặc nằm gọn bên trong `TableScan`, nghĩa là tác vụ đó đã được đẩy xuống nguồn thành công.
    

### 2. Tổng hợp 7 loại Pushdown & Cách nhận biết trên `EXPLAIN`

| **Loại Pushdown**           | **Tác dụng chính**                                                                                                               | **Dấu hiệu nhận biết thành công trên EXPLAIN**                                                                   |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **1. Predicate Pushdown**   | Lọc theo **dòng** (đẩy điều kiện trong mệnh đề `WHERE` xuống nguồn).                                                             | Không còn node `ScanFilterProject` xử lý điều kiện lọc đó.                                                       |
| **2. Projection Pushdown**  | Lọc theo **cột** (chỉ đọc đúng các cột có mặt trong `SELECT` và các mệnh đề liên quan).                                          | Phần `Layout` của `TableScan` chỉ liệt kê đúng các cột được truy vấn.                                            |
| **3. Dereference Pushdown** | Lọc sâu tới từng **trường (field)** bên trong kiểu dữ liệu cấu trúc lồng nhau `ROW` (ví dụ trong Hive), không cần đọc cả struct. | File reader chỉ đọc đúng field được chỉ định thay vì toàn bộ cột `ROW`.                                          |
| **4. Aggregation Pushdown** | Đẩy các phép gom nhóm (`GROUP BY`) và hàm tổng hợp (`COUNT`, `SUM`...) xuống nguồn tính trước.                                   | Biến mất node `Aggregate(PARTIAL)` / `Aggregate(FINAL)`. Hàm tổng hợp nằm thẳng trong `TableScan`.               |
| **5. Join Pushdown**        | Đẩy phép `JOIN` giữa các bảng xuống cho database nguồn thực hiện trước.                                                          | Biến mất node `Join`. Thay vào đó, `TableScan` chứa câu lệnh `Query[SELECT ... JOIN ...]` gửi thẳng xuống nguồn. |
| **6. Limit Pushdown**       | Đẩy giới hạn số dòng chưa sắp xếp (`LIMIT N`, `FETCH FIRST N`) xuống nguồn.                                                      | Nguồn chỉ trả về tối đa $N$ dòng thay vì truyền dư qua mạng.                                                     |
| **7. Top-N Pushdown**       | Kết hợp sắp xếp và lấy giới hạn đầu (`ORDER BY ... LIMIT N`).                                                                    | Biến mất node `TopN` / `TopNPartial`. Trong `TableScan` xuất hiện thông tin `sortOrder=[...] limit=N`.           |

### 3. Các điều kiện và giới hạn quan trọng cần nhớ

- **Với Aggregation Pushdown:**
    
    - Chỉ kích hoạt khi connector hỗ trợ chung và hỗ trợ đúng hàm tổng hợp đó.
        
    - **Các trường hợp không được hỗ trợ:** Gom nhóm phức tạp (`ROLLUP`, `CUBE`, `GROUPING SETS`), biểu thức bên trong hàm (`sum(a * b)`), ép kiểu dữ liệu (`sum(integer_column)`), hoặc hàm tổng hợp có kèm `ORDER BY` hay `FILTER`.
        
    - Nếu thêm điều kiện lọc không đẩy xuống được hoặc dùng hàm không hỗ trợ, Trino sẽ phải tự chạy hai bước `Aggregate(PARTIAL)` ở Worker và `Aggregate(FINAL)` sau bước `LocalExchange[HASH]`.
        
- **Với Join Pushdown:**
    
    - **Hai điều kiện bắt buộc:** Các bảng tham gia Join phải nằm trong **cùng một catalog** và toàn bộ điều kiện Join đều có thể push down được.
        
    - **Cảnh báo hiệu năng:** Thường thì Join Pushdown giúp giảm dữ liệu trước khi đưa về Trino, nhưng nếu phép Join làm phình số lượng dòng trả về (do quan hệ nhiều-nhiều), lượng dữ liệu truyền qua mạng từ nguồn về Trino có thể tăng lên và làm chậm query.
        
- **Với Top-N Pushdown:**
    
    - Khác với `Limit Pushdown` thông thường (lấy ngẫu nhiên $N$ dòng), `Top-N` đòi hỏi dữ liệu phải được sắp xếp chuẩn xác trước khi cắt lấy $N$ dòng đầu tiên.
        
    - Khi connector không hỗ trợ (ví dụ connector `tpch` trong tài liệu), Trino phải chạy `TopNPartial` trên từng phân mảnh dữ liệu ở tầng source, gom về qua `LocalExchange[SINGLE]` rồi mới chạy `TopN` cuối cùng ở Fragment 0.