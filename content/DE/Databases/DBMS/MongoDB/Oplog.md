**Oplog** (viết tắt của _Operations Log_) là một bộ sưu tập đặc biệt có kích thước cố định (capped collection) nằm trong cơ sở dữ liệu hệ thống `local` với tên gọi chính xác là **`local.oplog.rs`**. Đây là trái tim của cơ chế đồng bộ trong MongoDB Replica Set: mọi thay đổi dữ liệu trên Primary đều được ghi vào đây để các Secondary sao chép lại.

![[Pasted image 20261205190507.png]]

### 3 đặc tính cốt lõi của Oplog

- **Tính lũy đẳng (Idempotent):** Đây là đặc điểm quan trọng nhất của Oplog. Mỗi bản ghi trong Oplog mô tả trạng thái kết quả cuối cùng của document thay vì lưu câu lệnh tương đối. Ví dụ, nếu ứng dụng chạy lệnh tăng giá trị `$inc: { views: 1 }` từ 10 lên 11, Oplog sẽ lưu thành lệnh gán tuyệt đối `$set: { views: 11 }`. Nhờ vậy, Secondary có thể chạy lại một bản ghi Oplog nhiều lần (do mạng chập chờn hoặc khởi động lại) mà dữ liệu vẫn chính xác 100%, không bao giờ bị cộng dồn sai.
    
- **Cơ chế lưu trữ vòng tròn (Capped Collection):** Khác với Binary Log của MySQL hay WAL của PostgreSQL tạo ra nhiều tệp tin rời rạc, Oplog là một collection duy nhất hoạt động như một bộ đệm vòng (ring buffer). Khi dung lượng chạm ngưỡng cấu hình, MongoDB tự động xóa các bản ghi Oplog cũ nhất để lấy chỗ cho bản ghi mới.
    
- **Phân tách một giao dịch lớn thành nhiều bản ghi nhỏ:** Nếu một lệnh cập nhật trên Primary tác động tới 1.000 document cùng lúc (`updateMany`), Primary sẽ tách thành **1.000 bản ghi Oplog độc lập**—mỗi bản ghi tương ứng với đúng 1 document được sửa đổi.
    

### Cấu trúc thực tế của một bản ghi Oplog

Mỗi sự kiện ghi trong `local.oplog.rs` là một tài liệu BSON tiêu chuẩn gồm các trường chính sau:

```json
{
  "ts": Timestamp(1733400120, 1),
  "t": NumberLong(4),
  "op": "u",
  "ns": "ecommerce.orders",
  "o2": { "_id": ObjectId("67518a2b...") },
  "o": { "$v": 2, "diff": { "u": { "status": "PAID" } } }
}
```

| **Trường**           | **Ý nghĩa**                                                                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`ts` (Timestamp)** | Dấu thời gian logic gồm 2 phần: thời gian Unix (giây) và số thứ tự tăng dần trong cùng một giây. Dùng để sắp xếp thứ tự thực thi.                       |
| **`t` (Term)**       | Nhiệm kỳ của Primary tạo ra bản ghi này (tăng lên mỗi khi cụm tổ chức bầu chọn Primary mới).                                                            |
| **`op` (Operation)** | Loại thao tác: `"i"` (Insert), `"u"` (Update), `"d"` (Delete), `"c"` (Command như tạo/xóa collection, index), `"n"` (No-op dùng để giữ nhịp heartbeat). |
| **`ns` (Namespace)** | Tên database và collection bị tác động (ví dụ: `ecommerce.orders`).                                                                                     |
| **`o` & `o2`**       | `o` chứa nội dung dữ liệu mới hoặc phần thay đổi (`diff`); `o2` chứa điều kiện định danh (thường là `_id`) của document bị cập nhật.                    |

### Quá trình Secondary đồng bộ Oplog

1. **Initial Sync (Đồng bộ khởi tạo):** Khi một Secondary mới tinh gia nhập cụm, nó sao chép toàn bộ dữ liệu hiện có từ Primary, đồng thời ghi nhận mốc `ts` tại thời điểm bắt đầu và áp dụng toàn bộ các bản ghi Oplog phát sinh trong lúc đang sao chép.
    
2. **Tailing Oplog (Bám đuôi liên tục):** Sau khi khớp dữ liệu, Secondary mở một con trỏ đặc biệt (tailable cursor) trỏ thẳng vào `local.oplog.rs` của Primary. Mỗi khi Primary ghi thêm sự kiện mới, Secondary kéo về, ghi vào `local.oplog.rs` của chính nó và thực thi song song trên nhiều luồng.
    

### Rủi ro "Rơi khỏi cửa sổ Oplog" (Falling off the Oplog)

Khoảng thời gian tính từ bản ghi Oplog cũ nhất đến bản ghi mới nhất đang lưu trong `local.oplog.rs` gọi là **Oplog Window** (cửa sổ lưu trữ Oplog).

- **Tình huống lỗi:** Giả sử dung lượng Oplog của bạn chỉ chứa đủ dữ liệu cho **4 tiếng** ghi liên tục. Nếu một máy Secondary bị tắt để bảo trì trong **6 tiếng**, khi bật lại, tọa độ `ts` cuối cùng mà Secondary đang giữ đã bị Primary ghi đè mất.
    
- **Hậu quả:** Secondary rơi vào trạng thái `RECOVERING` vĩnh viễn và báo lỗi không thể đồng bộ tiếp. Quản trị viên buộc phải xóa sạch dữ liệu trên Secondary đó để chạy lại **Initial Sync** từ đầu (rất tốn thời gian và băng thông nếu database nặng hàng trăm GB).
    
- **Cách phòng tránh:** Cấu hình dung lượng Oplog đủ lớn (thường từ 5% đến 10% dung lượng ổ đĩa trống, đảm bảo Oplog Window tối thiểu 24–48 tiếng) và thiết lập ngưỡng giữ tối thiểu bằng tham số `storage.oplogMinRetentionHours` trong tệp `mongod.conf`.
    

### Lệnh kiểm tra nhanh Oplog Window

Bạn có thể kết nối vào node Primary qua `mongosh` và chạy lệnh sau để biết Oplog hiện tại đang lưu được bao nhiêu giờ dữ liệu:

```js
db.getReplicationInfo()
```

Hãy chú ý chỉ số **`timeDiffHours`**: nếu con số này quá nhỏ (ví dụ dưới 12 tiếng), bạn nên tăng kích thước Oplog bằng lệnh `replSetResizeOplog` (có thể thực hiện nóng mà không cần khởi động lại database).