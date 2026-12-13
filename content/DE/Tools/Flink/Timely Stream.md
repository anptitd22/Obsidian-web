### 1. Timely Stream Processing là gì?

- **Khái niệm:** Là phần mở rộng của _Stateful Stream Processing_, trong đó **yếu tố thời gian đóng vai trò trực tiếp** vào logic tính toán.
    
- **Ứng dụng tiêu biểu:**
    
    - Phân tích chuỗi thời gian (Time series analysis).
        
    - Tính toán tổng hợp theo khung thời gian cố định hoặc động (Windowing).
        
    - Xử lý sự kiện phức hợp (CEP) nơi thứ tự và thời điểm phát sinh sự kiện quyết định kết quả nghiệp vụ.
        

### 2. Hai khái niệm Thời gian: Processing Time vs. Event Time

![Diagram comparing event time and processing time in stream processing, showing how events flow through the system](https://docs.confluent.io/cloud/current/_images/flink-event-time-and-processing-time.svg)![Diagram comparing event time and processing time in stream processing, showing how events flow through the system](https://docs.confluent.io/cloud/current/_images/flink-event-time-and-processing-time.svg)![[Pasted image 20261213182529.png]]

Việc chọn loại thời gian quyết định cách Flink gom nhóm dữ liệu vào các cửa sổ (Windows) và độ chính xác của kết quả:

|**Tiêu chí**|**Processing Time (Thời gian xử lý)**|**Event Time (Thời gian sự kiện)**|
|---|---|---|
|**Định nghĩa**|Dựa trên **đồng hồ hệ thống (wall clock)** của máy trạm đang thực thi toán tử (operator) đó.|Dựa trên **thời điểm thực tế sự kiện phát sinh** tại thiết bị gốc (timestamp được nhúng sẵn trong bản ghi).|
|**Cơ chế đo tiến độ**|Đồng hồ phần cứng chạy tự nhiên theo thời gian thực.|Phụ thuộc hoàn toàn vào dữ liệu thông qua cơ chế **Watermarks**.|
|**Hiệu năng & Độ trễ**|Nhanh nhất, độ trễ thấp nhất vì không cần đồng bộ hay chờ đợi giữa các luồng.|Có độ trễ nhất định do phải chờ các sự kiện đến muộn/sai thứ tự (out-of-order).|
|**Tính tất định (Determinism)**|**Không tất định:** Kết quả thay đổi nếu tốc độ mạng, độ trễ hàng đợi (Kafka) thay đổi hoặc chạy lại dữ liệu cũ.|**Tất định cao:** Cho ra cùng một kết quả bất kể thứ tự đến hay thời điểm chạy lại dữ liệu lịch sử (với điều kiện dữ liệu đến đủ).|

- _Ví dụ thực tế:_ Nếu hệ thống bắt đầu chạy lúc 9:15 sáng với cửa sổ theo giờ (hourly window):
    
    - **Processing Time:** Cửa sổ đầu tiên gom mọi bản ghi tới máy xử lý từ 9:15 đến 10:00.
        
    - **Event Time:** Cửa sổ [09:00 - 10:00) gom mọi bản ghi có timestamp sinh ra trong khoảng 9:00 đến 10:00, dù 10:05 bản ghi đó mới truyền tới Flink.
        

### 3. Event Time và Watermarks (Mốc thời gian)

Vì Event Time tách biệt hoàn toàn với đồng hồ thực tế (ví dụ: Flink có thể đọc lại 1 tuần dữ liệu cũ trong Kafka chỉ trong vài giây), hệ thống cần một cơ chế để biết _"thời gian sự kiện đã trôi đến đâu"_ nhằm đóng các cửa sổ đang mở. Cơ chế đó là **Watermarks**.

#### A. Nguyên lý hoạt động của Watermark

![[Pasted image 20261213181221.png]]

- **Bản chất:** Watermark là các bản ghi đặc biệt mang dấu thời gian $t$, được chèn vào luồng dữ liệu và trôi cùng các sự kiện thông thường.
    
- **Ý nghĩa của `Watermark(t)`:** Là một tuyên bố với hệ thống rằng: _"Thời gian sự kiện đã đạt tới mốc $t$, sẽ không còn sự kiện nào có timestamp $t' \le t$ xuất hiện nữa"_.
    
- **Tác động:** Khi một operator nhận được `Watermark(t)`, nó cập nhật đồng hồ Event Time nội bộ lên giá trị $t$ và kích hoạt tính toán/đóng các cửa sổ có thời gian kết thúc $\le t$.
    
- **Tính kế thừa:** Một sự kiện mới được tạo ra từ một operator sẽ kế thừa timestamp từ chính sự kiện gốc tạo ra nó (hoặc từ Watermark đã kích hoạt việc tạo ra nó).
    

#### B. Watermarks trong luồng song song (Parallel Streams)

![[Pasted image 20261213181235.png]]

- **Tại Source:** Mỗi phân vùng (subtask) của Source tự sinh Watermark độc lập để đo tiến độ thời gian của riêng luồng đó.
    
- **Tại Operator nhận nhiều đầu vào** (ví dụ: sau lệnh `keyBy()`, `union()`, `partition()`):
    
    - Operator sẽ theo dõi Watermark từ tất cả các luồng đầu vào.
        
    - **Quy tắc cốt lõi:** Thời gian sự kiện hiện tại của operator luôn bằng **giá trị nhỏ nhất (`MIN`)** trong số các Watermark của tất cả luồng đầu vào. Điều này đảm bảo operator không vội vàng đóng cửa sổ khi vẫn còn một luồng nhánh đang xử lý chậm.
        

### 4. Lateness (Dữ liệu đến trễ)

- **Nguyên nhân:** Trong thực tế (mạng chập chờn, thiết bị di động mất kết nối), luôn có những sự kiện bị trễ bất thường và vi phạm quy tắc Watermark — tức là bản ghi có timestamp $t' \le t$ lại tới nơi **sau** khi `Watermark(t)` đã đi qua.
    
- **Vấn đề đánh đổi (Trade-off):** Nếu cố tình trì hoãn Watermark quá lâu để chờ mọi dữ liệu trễ, toàn bộ hệ thống sẽ bị tăng độ trễ (latency) nghiêm trọng.
    
- **Giải pháp:** Flink chấp nhận thiết lập Watermark ở mức hợp lý và cung cấp cơ chế **Allowed Lateness** (độ trễ cho phép) để xử lý riêng các bản ghi đến sau Watermark (ví dụ: cập nhật lại kết quả cửa sổ đã đóng hoặc đẩy ra luồng phụ Side Output).
    

### 5. Windowing (Cửa sổ xử lý)

Vì luồng dữ liệu là vô tận (unbounded), không thể thực hiện các phép tổng hợp (`count`, `sum`) trên toàn bộ luồng mà phải chia nhỏ thành các **Windows**.


#### Phân loại theo cách kích hoạt:

1. **Time-driven (Theo thời gian):** Gom dữ liệu theo khoảng thời gian (VD: mỗi 30 giây).
    
2. **Data-driven (Theo số lượng phần tử):** Gom dữ liệu theo số lượng bản ghi (VD: mỗi 100 phần tử).
    

#### 3 mô hình Window phổ biến nhất:

![[Pasted image 20261213182147.png]]

- **Tumbling Windows (Cửa sổ cuộn / không chồng lấn):** Chia dòng thời gian thành các đoạn có độ dài cố định và nối tiếp nhau (VD: `[00:00-00:05)`, `[00:05-00:10)`). Mỗi sự kiện chỉ thuộc về **duy nhất 1 cửa sổ**.
    
- **Sliding Windows (Cửa sổ trượt / có chồng lấn):** Có kích thước cố định (size) nhưng trượt đi theo một bước nhảy (slide) ngắn hơn (VD: cửa sổ dài 10 phút, trượt mỗi 5 phút). Một sự kiện có thể thuộc về **nhiều cửa sổ** cùng lúc.
    
- **Session Windows (Cửa sổ phiên):** Không có kích thước cố định, được xác định bởi khoảng thời gian nghỉ (**inactivity gap**). Nếu không có sự kiện mới nào xuất hiện sau một khoảng thời gian quy định, cửa sổ phiên đó sẽ đóng lại.