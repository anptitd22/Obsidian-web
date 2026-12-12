### 1. Dynamic Filtering là gì & Vấn đề giải quyết

- **Bài toán thực tế:** Khi thực hiện `JOIN` giữa bảng dữ liệu lớn (**Fact** — bên trái / _Probe side_) và bảng danh mục nhỏ có điều kiện lọc (**Dimension** — bên phải / _Build side_), nếu không có Dynamic Filtering, Trino chỉ đẩy điều kiện lọc xuống bảng Dimension, còn bảng Fact bị quét toàn bộ từ dưới lên rồi mới loại bỏ các dòng không khớp ở bước Join. Điều này gây lãng phí lớn về I/O ổ đĩa và băng thông mạng.
    
- **Cơ chế giải quyết:** Thay vì quét mù bảng Fact, Trino sẽ đọc và lọc bảng Dimension trước để lấy ra tập các giá trị khóa join thỏa mãn điều kiện, sau đó tạo thành một **bộ lọc động lúc chạy (runtime predicate)** và đẩy ngược xuống quá trình quét bảng Fact để bỏ qua các dữ liệu không liên quan ngay từ đầu.
    
- **Lợi ích:** Giảm thời gian chạy query, giảm lưu lượng mạng giữa Trino và nguồn dữ liệu, đồng thời giảm tải cho hệ thống lưu trữ/database nguồn.
    

### 2. Luồng hoạt động theo kiểu Join

- **Với Broadcast Join:** Bộ lọc động thu thập được từ bảng Dimension sẽ đẩy thẳng vào tác vụ đọc bảng Fact ngay trên cùng một Worker. Đồng thời, thông tin này được gửi lên Coordinator để loại bỏ các phân vùng (partition/split) không chứa dữ liệu khớp ngay từ bước chia việc — kỹ thuật này gọi là **Dynamic Partition Pruning** (rất hiệu quả với Hive).
    
- **Với Partitioned Join:** Coordinator chờ thu thập đầy đủ bộ lọc động từ các node, tổng hợp lại rồi gửi phân phối xuống tất cả Worker để áp dụng vào bước đọc bảng Fact.
    
- **Bật/Tắt:** Tính năng này mặc định **BẬT**. Có thể tắt qua file cấu hình (`enable-dynamic-filtering=false`) hoặc theo từng phiên làm việc (`SET SESSION enable_dynamic_filtering = false`).
    

### 3. Điều kiện áp dụng & Cách kiểm tra trên `EXPLAIN`

- **Loại Join hỗ trợ:** `INNER JOIN` và `RIGHT JOIN` (với các toán tử `=`, `<`, `<=`, `>`, `>=`, `IS NOT DISTINCT FROM`), và `SEMI-JOIN` (với `IN`).
    
- **Sự hỗ trợ của Connector:** Connector của bảng Fact phải hỗ trợ nhận bộ lọc động (ví dụ: Hive connector dùng bộ lọc này để bỏ qua các stripe/row-group không khớp trong file ORC và Parquet).
    
- **Cách đọc `EXPLAIN` / `EXPLAIN ANALYZE`:**
    
    - Tại node `InnerJoin`: Xuất hiện dòng `dynamicFilterAssignments = {d_date_sk -> #df_370}` (nghĩa là giá trị từ cột `d_date_sk` được gom thành bộ lọc mã `#df_370`).
        
    - Tại node `ScanFilterProject` của bảng Fact (`store_sales`): Xuất hiện `dynamicFilters = {"ss_sold_date_sk" = #df_370}` (xác nhận bộ lọc đã được đẩy thành công xuống bước đọc bảng lớn).
        
    - Trên **Web UI** (`QueryInfo` JSON): Có thể theo dõi chi tiết thời gian thu thập (`collectionDuration`) trong `dynamicFiltersStats` và số lượng split đã lọc được qua chỉ số `dynamicFilterSplitsProcessed`.
        

### 4. Ngưỡng thu thập (Thresholds) & Thiết kế bảng tối ưu

- **Vai trò của Cost-Based Optimizer (CBO):** Để Dynamic Filtering kích hoạt đúng, bảng nhỏ hơn bắt buộc phải được xếp ở **Build side (bên phải)**. Do đó, cần chạy `ANALYZE` để giữ **Table Statistics** luôn cập nhật giúp CBO tính toán chính xác.
    
- **Hai chế độ thu thập bộ lọc (tự động chuyển đổi để tiết kiệm CPU):**
    
    1. **Distinct Values:** Lưu danh sách từng giá trị khóa riêng biệt (độ chính xác cao nhất).
        
    2. **Min-Max Range:** Khi số lượng dòng ở bảng Dimension vượt quá ngưỡng cấu hình (`max-distinct-values-per-driver` hoặc `max-size-per-driver`), Trino tự chuyển sang chỉ lấy giá trị nhỏ nhất và lớn nhất (`Min - Max`) để giảm tải CPU. Dù kém chi tiết hơn, bộ lọc khoảng này vẫn cắt giảm được rất nhiều dữ liệu nếu khóa join có tính sắp xếp.
        
- **Mở rộng cho bảng Build lớn:** Mặc định Trino giới hạn kích thước bộ lọc ở mức nhỏ (`dynamic-filtering.small.*`). Nếu bảng Dimension sau khi lọc vẫn khá lớn, có thể bật `enable-large-dynamic-filters` (hoặc session `enable_large_dynamic_filters`) để dùng nhóm ngưỡng lớn hơn (`dynamic-filtering.large.*`).
    
- **Mẹo thiết kế bảng Dimension:** Nên thiết kế khóa chính (Surrogate Key) đồng biến hoặc tương quan với cột hay dùng để lọc. Ví dụ: `d_date_sk` tăng dần theo ngày thực tế, hoặc khóa địa chỉ ghép theo thứ tự phân cấp `COUNTRY-STATE-ZIP-ID`. Nhờ vậy, ngay cả khi truy vấn lọc ra hàng nghìn dòng và Trino chuyển sang chế độ `Min-Max`, khoảng giá trị vẫn nằm gọn trong một vùng hẹp và loại bỏ tối đa dữ liệu thừa ở bảng Fact.
    

### 5. Một số giới hạn cần lưu ý

- Không hỗ trợ thu thập bộ lọc dạng **Min-Max** cho kiểu dữ liệu số thực (`DOUBLE`, `REAL`) và các kiểu dữ liệu không thể sắp xếp.
    
- Không hỗ trợ Dynamic Filtering cho kiểu `DOUBLE` và `REAL` khi dùng điều kiện `IS NOT DISTINCT FROM`.
    
- Hỗ trợ tốt nếu có phép ép kiểu (cast) từ kiểu dữ liệu khóa bên Build sang bên Probe, nhưng rất hạn chế ở chiều ngược lại (ép kiểu từ Probe sang Build).