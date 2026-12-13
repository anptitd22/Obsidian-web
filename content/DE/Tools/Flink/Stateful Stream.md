### 1. State (Trạng thái) là gì?

![[Pasted image 20261213174503.png]]

- **Khái niệm:** Khác với các tác vụ không trạng thái (_stateless_ - chỉ xử lý độc lập từng sự kiện đơn lẻ như parse dữ liệu), **Stateful operations** là các tác vụ **ghi nhớ thông tin xuyên suốt nhiều sự kiện** đi qua hệ thống.
    
- **Ví dụ thực tế:**
    
    - Tìm kiếm chuỗi mẫu sự kiện (CEP): Lưu trữ chuỗi các sự kiện đã gặp tính đến hiện tại.
        
    - Tính tổng hợp theo khung thời gian (Windowing - phút/giờ/ngày): Lưu trữ các giá trị tổng hợp đang chờ hoàn tất.
        
    - Huấn luyện Machine Learning trên luồng dữ liệu: Lưu trữ phiên bản tham số (parameters) hiện tại của mô hình.
        
    - Quản lý dữ liệu lịch sử: Cho phép truy xuất nhanh các sự kiện trong quá khứ.
        
- **Tại sao Flink cần quản lý State?**
    
    1. **Chịu lỗi (Fault Tolerance):** Phục hồi trạng thái thông qua _Checkpoints_ và _Savepoints_ khi gặp sự cố.
        
    2. **Mở rộng quy mô (Rescaling):** Tự động phân phối lại State sang các nút xử lý (parallel instances) mới khi tăng/giảm tài nguyên.
        

### 2. Keyed State (Trạng thái theo khóa)

- **Bản chất:** Hoạt động như một kho lưu trữ Key/Value nhúng (embedded key/value store) nằm ngay tại node xử lý.
    
- **Nguyên tắc hoạt động:**
    
    - Chỉ dùng được trên **Keyed Streams** (sau bước phân vùng dữ liệu theo key).
        
    - State được phân vùng và phân phối **gắn chặt (co-located)** với luồng dữ liệu có cùng key. Một operator chỉ truy cập được state của đúng key đang xử lý.
        
    - **Lợi ích:** Mọi thao tác cập nhật state đều diễn ra cục bộ (local), đảm bảo tính nhất quán mà không tốn chi phí quản lý giao dịch phân tán (transaction overhead).
        
- **Key Groups (Nhóm khóa):**
    
    - Là đơn vị nguyên tử (nhỏ nhất) để Flink phân phối lại Keyed State khi rescaling.
        
    - Tổng số lượng Key Groups **bằng đúng giá trị `maxParallelism`** (độ song song tối đa) được cấu hình. Mỗi instance song song sẽ phụ trách một hoặc nhiều Key Groups.
        

### 3. State Persistence (Lưu trữ bền vững) & Cơ chế chịu lỗi

Flink đạt được ngữ nghĩa xử lý **Exactly-once** (chính xác một lần) bằng cách kết hợp **Stream Replay (Phát lại luồng)** và **Checkpointing (Tạo điểm kiểm tra)**.

- **Quy trình khi xảy ra lỗi (Failure Recovery):**
    
    1. Flink dừng toàn bộ luồng xử lý phân tán.
        
    2. Khởi động lại các operator và nạp lại trạng thái từ **Checkpoint thành công gần nhất ($k$)**.
        
    3. Yêu cầu nguồn dữ liệu (Source - ví dụ Apache Kafka) tua lại và đọc từ vị trí đã lưu trong checkpoint ($S_k$).
        
    
    - _Lưu ý:_ Mặc định Checkpointing bị **tắt**. Nguồn dữ liệu bắt buộc phải có khả năng tua lại (rewindable) như Kafka thì cơ chế này mới phát huy tối đa tác dụng.
        
- **Đánh đổi (Trade-off) của Checkpoint Interval:**
    
    - Chu kỳ tạo checkpoint ngắn $\rightarrow$ Tốn tài nguyên khi chạy bình thường, nhưng phục hồi cực nhanh (ít dữ liệu phải đọc lại).
        
    - Chu kỳ dài $\rightarrow$ Chạy mượt hơn, nhưng khi lỗi sẽ mất nhiều thời gian để xử lý lại dữ liệu.
        

### 4. Checkpointing: Cơ chế lõi (Chandy-Lamport biến thể)

Flink sử dụng cơ chế chụp nhanh bất đồng bộ (Asynchronous Snapshots) dựa trên thuật toán **Chandy-Lamport**.

#### A. Stream Barriers (Rào cản luồng)

![[Pasted image 20261213174551.png]]

- Là các thẻ đánh dấu đặc biệt được chèn vào luồng dữ liệu tại Source (mang theo ID của snapshot $n$).
    
- **Đặc tính:** Trôi theo dòng dữ liệu, **không bao giờ vượt mặt (overtake)** các bản ghi (records) và không làm gián đoạn luồng. Nó chia dữ liệu thành 2 phần: thuộc snapshot $n$ (đi trước barrier) và thuộc snapshot $n+1$ (đi sau barrier).
    
- **Luồng đi:** Source chèn barrier $n$ (ghi nhận offset $S_n$ báo cho JobManager) $\rightarrow$ Các operator trung gian nhận barrier từ **tất cả** đầu vào thì đẩy barrier đi tiếp $\rightarrow$ Sink nhận đủ barrier thì báo cáo hoàn thành snapshot $n$ cho JobManager.
    

![[Pasted image 20261213174648.png]]

#### B. Aligned Checkpointing (Checkpoint có căn chỉnh - Mặc định)

Áp dụng cho các operator có nhiều luồng đầu vào (ví dụ: sau thao tác `join` hoặc `shuffle`):

![[Pasted image 20261213175134.png]]

1. Khi nhận được barrier $n$ từ một luồng đầu vào, operator **tạm dừng xử lý** luồng đó (đưa dữ liệu mới vào buffer) để chờ barrier $n$ từ các luồng đầu vào còn lại (tránh trộn lẫn dữ liệu của snapshot $n$ và $n+1$).
    
2. Khi đã nhận đủ barrier $n$ từ mọi đầu vào:
    
    - Đẩy hết dữ liệu đang chờ ra đầu ra, sau đó phát tiếp barrier $n$ xuống hạ nguồn.
        
    - **Chụp nhanh State hiện tại** (Snapshot state) và ghi bất đồng bộ xuống State Backend.
        
    - Tiếp tục xử lý dữ liệu từ các buffer đang chờ.
        

#### C. Unaligned Checkpointing (Checkpoint không căn chỉnh - Từ Flink 1.11)

![[Pasted image 20261213174856.png]]

- **Vấn đề giải quyết:** Khi hệ thống bị nghẽn (backpressure), việc chờ căn chỉnh barrier ở các luồng chậm có thể mất hàng giờ.
    
- **Cơ chế:**
    
    - Ngay khi nhận được barrier $n$ đầu tiên, operator **đẩy ngay barrier đó xuống đầu ra** (bỏ qua hàng đợi in-flight data).
        
    - Tất cả các bản ghi bị barrier "vượt mặt" (in-flight data nằm trong input/output buffer) sẽ được **lưu kèm vào chung với state của operator**.
        
- **Đánh đổi:** Barrier chạm tới Sink cực nhanh, nhưng làm tăng áp lực I/O lên State Backend vì phải lưu thêm dữ liệu đang truyền tải. _Lưu ý: Savepoint luôn luôn là Aligned._
    

### 5. State Backends & Savepoints

![[Pasted image 20261213174935.png]]

|**Thành phần**|**Đặc điểm & Vai trò**|
|---|---|
|**State Backends**|Quyết định **cách thức và nơi lưu trữ** state (VD: lưu trong RAM dưới dạng HashMap hoặc lưu ra đĩa qua **RocksDB** cho state siêu lớn) và cách chụp snapshot (thường đẩy lên HDFS/S3). Có thể đổi cấu hình mà không cần sửa code.|
|**Savepoints**|Bản chất giống hệt Checkpoint nhưng **do người dùng kích hoạt thủ công** và **không tự động bị xóa** khi có checkpoint mới. Dùng để nâng cấp code, cập nhật phiên bản Flink hoặc di chuyển cluster mà không mất dữ liệu trạng thái.|

### 6. So sánh chế độ: Exactly-Once vs. At-Least-Once

- **Exactly-Once (Chính xác 1 lần):** Bật tính năng _Barrier Alignment_. Đảm bảo mỗi bản ghi chỉ tác động lên State đúng 1 lần duy nhất sau khi phục hồi lỗi. Đánh đổi bằng một chút độ trễ (vài mili-giây) do phải chờ căn chỉnh luồng.
    
- **At-Least-Once (Ít nhất 1 lần):** Bỏ qua bước _Barrier Alignment_ để đạt độ trễ siêu thấp. Operator cứ tiếp tục xử lý dữ liệu từ luồng nhanh trong lúc chờ barrier từ luồng chậm. Khi khôi phục lỗi, các bản ghi thuộc snapshot $n+1$ đã lỡ xử lý trước đó sẽ bị **xử lý lặp lại (duplicate)**.
    
- _Ngoại lệ:_ Nếu pipeline chỉ gồm các tác vụ song song độc lập (`map`, `filter`, `flatMap` - không có shuffle/join), chế độ At-Least-Once vẫn tự động đạt được **Exactly-Once**.
    

### 7. State và Fault Tolerance trong Batch Mode

Flink coi xử lý lô (Batch) là trường hợp đặc biệt của Stream với dữ liệu hữu hạn (bounded streams):

- **Không dùng Checkpointing:** Khi gặp lỗi, Flink chỉ cần chạy lại (replay) toàn bộ dữ liệu từ đầu vì dữ liệu có điểm kết thúc. Điều này giúp quá trình chạy bình thường đạt tốc độ tối đa (không tốn chi phí tạo snapshot), dồn chi phí sang lúc phục hồi lỗi.
    
- **State Backend tối giản:** Sử dụng cấu trúc dữ liệu in-memory hoặc out-of-core đơn giản thay vì hệ thống đánh chỉ mục Key/Value phức tạp như trong Streaming.