### 1. Tổng quan về Spill to Disk

- **Mục đích:** Khi thực hiện các truy vấn ngốn nhiều bộ nhớ, Trino cho phép đẩy (offload) dữ liệu trung gian xuống ổ đĩa cứng. Điều này giúp query tiếp tục chạy hoàn tất thay vì bị hủy (kill) ngay lập tức khi vượt quá giới hạn RAM (`query_max_memory` hoặc `query_max_memory_per_node`).
    
- **Bản chất:** Hoạt động tương tự cơ chế _page swapping_ của hệ điều hành nhưng được Trino tự quản lý ở tầng ứng dụng để tối ưu cho việc xử lý dữ liệu phân tán.
    
- **Cảnh báo (Legacy):** Đây là tính năng cũ của Trino. Trong các hệ thống hiện đại, Trino khuyến nghị chuyển sang dùng [[Fault-tolerant execution]] kết hợp với _task retry policy_ và _Exchange manager_ để xử lý các truy vấn nặng một cách ổn định hơn.
    

### 2. Cơ chế quản lý bộ nhớ & Revocable Memory

- **Vấn đề của giới hạn cứng:** Bình thường, Trino sẽ kill ngay các query vượt hạn mức RAM để đảm bảo công bằng và tránh deadlock. Cách này hiệu quả với nhiều query nhỏ, nhưng lại khiến các query phân tích lớn rất dễ chết giữa chừng.
    
- **Bộ nhớ có thể thu hồi (Revocable Memory):** Trino cho phép query mượn thêm vùng RAM _revocable_ (không tính vào giới hạn cứng).
    
    - Khi cluster đang rảnh, query nặng có thể tận dụng tối đa RAM trống để chạy cực nhanh.
        
    - Khi cluster thiếu RAM cho các query khác, Memory Manager sẽ **thu hồi** vùng nhớ này, buộc query đang chạy phải xả (spill) dữ liệu tạm xuống đĩa và xử lý tiếp sau.
        
- **Đánh đổi hiệu năng & Giới hạn:**
    
    - Query phải spill xuống đĩa có thể chạy **chậm hơn hàng chục đến hàng trăm lần** so với chạy hoàn toàn trên RAM do bị nghẽn cổ chai ở tốc độ đọc/ghi ổ đĩa.
        
    - Bật spill không đảm bảo 100% tránh được lỗi _Out of Memory (OOM)_. Nếu Trino không thể chia nhỏ dữ liệu trung gian thành các mảnh (chunk) đủ vừa với RAM khả dụng lúc đọc lại từ đĩa, query vẫn sẽ gặp lỗi OOM.
        

### 3. Cấu hình ổ đĩa, Nén và Mã hóa

- **Ổ đĩa Spill (`spiller-spill-path`):**
    
    - Vì thao tác ghi/đọc lại rất tốn I/O, nên cấu hình nhiều đường dẫn trỏ tới các ổ đĩa vật lý độc lập. Trino quản lý các ổ này theo kiểu **JBOD** (không cần dùng RAID).
        
    - **Lưu ý an toàn:** Không đặt đường dẫn spill trên ổ đĩa hệ điều hành hoặc ổ đang chạy JVM và ghi log, vì việc bão hòa I/O đĩa có thể làm mất ổn định hoặc sập cả cluster.
        
- **Nén dữ liệu (`spill-compression-codec`):** Nén các trang dữ liệu (spilled pages) trước khi ghi xuống đĩa. Giúp giảm dung lượng và áp lực I/O ổ đĩa, đánh đổi bằng việc tăng tải CPU để nén và giải nén.
    
- **Mã hóa dữ liệu (`spill-encryption-enabled`):** Mã hóa nội dung file spill bằng khóa bí mật sinh ngẫu nhiên cho từng file để bảo mật dữ liệu nhạy cảm. Việc này làm tăng tải CPU và giảm tốc độ ghi xuống đĩa, vì vậy nên giảm ngưỡng `memory-revoking-threshold` để Trino kích hoạt spill sớm hơn, bù đắp cho độ trễ mã hóa.
    

### 4. Các toán tử (Operations) hỗ trợ Spill

Không phải mọi thao tác trong SQL đều hỗ trợ spill. Hiện tại Trino hỗ trợ 4 nhóm toán tử chính:

1. **Joins:**
    
    - Trong phép Join, bảng nhỏ bên phải (**build table**) được nạp vào RAM và tiêu tốn nhiều bộ nhớ nhất, trong khi bảng lớn bên trái stream qua để khớp dữ liệu.
        
    - Khi `task.concurrency > 1`, build table được chia nhỏ thành số partition bằng đúng giá trị `task.concurrency`.
        
    - Khi chạm ngưỡng RAM, Trino đẩy một phần các partition của build table (kèm các dòng tương ứng của bảng còn lại) xuống đĩa, sau đó đọc lại từng partition một để hoàn tất phép join. Nhờ đó, đỉnh RAM tiêu thụ giảm xuống chỉ còn bằng kích thước của partition lớn nhất (xấp xỉ `1 / task.concurrency` nếu dữ liệu không bị lệch/skew).
        
2. **Aggregations (Các phép gom nhóm `GROUP BY`):**
    
    - Khi số lượng nhóm (groups) quá lớn làm tràn RAM, Trino ghi các kết quả tổng hợp tạm thời xuống đĩa, sau đó đọc lại và gộp (merge) dần với mức tiêu thụ bộ nhớ thấp hơn.
        
3. **Order By (Sắp xếp):**
    
    - Khi sắp xếp lượng dữ liệu khổng lồ, các đoạn dữ liệu đã sắp xếp cục bộ được ghi xuống đĩa khi thiếu RAM, sau đó đọc lên và trộn (merge sort) lại thành kết quả hoàn chỉnh.
        
4. **Window Functions (Hàm cửa sổ):**
    
    - Khi phân vùng cửa sổ (window) chứa quá nhiều dòng, kết quả trung gian được ghi xuống đĩa và đọc lại để gộp khi có RAM trống.
        
    - _Hạn chế:_ Cơ chế này vẫn có thể thất bại (gây OOM) trong một số trường hợp đặc biệt, chẳng hạn khi chỉ riêng một cửa sổ đơn lẻ (single window) đã có kích thước vượt quá toàn bộ RAM cho phép.