---
title: Checkpointing
source: https://medium.com/@geekycodes/checkpointing-in-apache-spark-how-to-break-long-lineage-and-improve-reliability-a5dc51da18d4
author:
published:
created: 2026-10-29
description: Learn how checkpoint() works, why long execution plans become expensive, and when reliable or local checkpointing makes sense in production…
tags:
  - Spark
---
### 1. Bản chất: checkpoint giải quyết vấn đề gì?

Spark xử lý dữ liệu theo kiểu **lazy**. Mỗi transformation không chạy ngay mà được nối thêm vào một "công thức" gọi là **lineage**. Với DataFrame, công thức này là **logical plan**.

Lineage có hai tác dụng: Spark biết cần tính gì, và khi mất một partition thì Spark **tính lại** được từ nguồn.

Vấn đề xuất hiện khi công thức trở nên quá dài:

|Triệu chứng|Nguyên nhân|
|---|---|
|Driver mất rất lâu trước khi job chạy|Catalyst phải analyze và optimize một plan khổng lồ|
|Lỗi `StackOverflowError`|Plan hoặc lineage quá sâu (thường gặp trong vòng lặp)|
|Mất một executor, job chạy lại rất lâu|Phải tính lại cả chuỗi dài từ đầu|
|`explain()` in ra hàng nghìn dòng|Plan phình to sau mỗi vòng lặp|

**Checkpoint = tính kết quả, ghi ra storage, rồi cắt đứt lineage.**  
DataFrame trả về sau checkpoint "quên" toàn bộ quá khứ. Với Spark, nó chỉ còn là dữ liệu đọc từ thư mục checkpoint.

```
Trước:  Source → T1 → T2 → ... → T200 → (plan khổng lồ)
Sau:    [Checkpoint data] → T201 → ...    (plan ngắn gọn)
```

---

### 2. Hai loại checkpoint

| |`checkpoint()` (Reliable)|`localCheckpoint()`|
|---|---|---|
|Lưu ở đâu|Thư mục checkpoint (HDFS, S3, ADLS...)|Bộ nhớ/disk của executor (block manager)|
|Cần `setCheckpointDir`?|✅ Bắt buộc|❌ Không|
|Tốc độ|Chậm hơn vì ghi ra storage ngoài|Nhanh hơn|
|Chịu lỗi|✅ Executor chết vẫn đọc lại được|❌ Executor chết thì **mất dữ liệu**, và không tính lại được vì lineage đã bị cắt|
|Dùng khi|Production, pipeline quan trọng|Chỉ cần cắt plan; job ngắn và chấp nhận rủi ro|

```python
spark.sparkContext.setCheckpointDir("s3a://bucket/checkpoints/")

df_ckpt  = df.checkpoint()          # reliable, eager=True mặc định
df_local = df.localCheckpoint()     # local,    eager=True mặc định
```

> ⚠️ **Theo tôi, đây là điểm nguy hiểm nhất của localCheckpoint:** nếu cluster bật **dynamic allocation**, executor có thể bị thu hồi khi rảnh, và dữ liệu checkpoint trên đó mất theo. Job sẽ fail mà không có cách nào tính lại.

---

### 3. Eager và Lazy

```python
df.checkpoint(eager=True)   # mặc định: chạy job và ghi dữ liệu NGAY LÚC GỌI
df.checkpoint(eager=False)  # chỉ đánh dấu, ghi khi có action sau đó
```

- **Eager** dễ kiểm soát vì ranh giới checkpoint chắc chắn đã có khi dòng code chạy xong. Nên dùng mặc định.
- **Lazy** chỉ hữu ích khi muốn gộp việc ghi checkpoint vào một action có sẵn. Tuy nhiên rất dễ nhầm là "đã checkpoint" trong khi thực ra chưa.

**Khác biệt quan trọng giữa DataFrame và RDD:**

- `DataFrame.checkpoint()` là eager theo mặc định, nên hoạt động như một action.
- `RDD.checkpoint()` **chỉ đánh dấu**. Phải gọi trước action đầu tiên, và dữ liệu chỉ được ghi khi action đó chạy.

```python
rdd.checkpoint()        # đánh dấu
rdd.count()             # lúc này mới ghi
rdd.isCheckpointed()    # True
```

---

### 4. Checkpoint, Cache/Persist và Write rồi Read

Đây là phần hay bị hỏi phỏng vấn nhất:

| |Cache / Persist|Checkpoint|Write Parquet rồi Read lại|
|---|---|---|---|
|Mục đích chính|**Tái sử dụng** dữ liệu|**Cắt lineage**|Cắt lineage và lưu lâu dài|
|Cắt lineage?|❌ Không, vẫn giữ plan gốc|✅ Có|✅ Có|
|Khi mất dữ liệu|Tính lại từ lineage|Đọc lại file checkpoint|Đọc lại file|
|Lazy?|Lazy, cần action|Eager (mặc định)|Eager|
|Vòng đời|Kết thúc cùng app hoặc `unpersist()`|File **còn lại** sau khi app kết thúc|Tự quản lý|
|Kiểm soát|Thấp|Trung bình|Cao (format, partition, path)|

**Cách nhớ:**

- Tính lại **tốn kém** và dùng lại nhiều lần → **cache**.
- **Bản thân chuỗi phụ thuộc** là vấn đề → **checkpoint**.

> 💡 **Quan điểm cá nhân:** trong production, nhiều team (tôi cũng vậy) thường thay checkpoint bằng **`df.write.parquet(path)` rồi `spark.read.parquet(path)`**. Cách này có cùng hiệu quả cắt lineage, nhưng mình kiểm soát được đường dẫn, format, partitioning và lịch dọn dẹp. File còn đọc được bằng tool khác để debug, và có thể dùng lại khi chạy lại job.

---

### 5. Các "bẫy" ít được nhắc đến

**① Dữ liệu có thể bị tính hai lần.**  
Với RDD, Spark chạy một job để tính kết quả, rồi một job khác tính lại để ghi checkpoint, trừ khi RDD đã được persist. Vì vậy tài liệu RDD khuyên **persist trước khi checkpoint**:

python

```python
rdd.persist()
rdd.checkpoint()
rdd.count()
```

Với DataFrame phức tạp, nếu thấy job checkpoint chạy lâu bất thường, hãy kiểm tra trong Spark UI xem có bị tính lại không.

**② File checkpoint KHÔNG tự xóa.**  
Mặc định `spark.cleaner.referenceTracking.cleanCheckpoints = false`, nên thư mục checkpoint sẽ phình mãi. Cách xử lý:

- bật config đó thành `true`, hoặc
- đặt lifecycle policy trên S3/ADLS, hoặc
- tự xóa thư mục cuối job.

**③ Thư mục checkpoint phải là storage dùng chung.**  
Đường dẫn local kiểu `/tmp/ckpt` chỉ chạy được ở local mode. Trên cluster, mọi executor phải ghi và đọc được thư mục này, nên cần HDFS, S3 hoặc ADLS.

**④ Phải dùng DataFrame được TRẢ VỀ.**


```python
df.checkpoint()              # ❌ sai: df vẫn mang plan cũ
df = df.checkpoint()         # ✅ đúng
```

**⑤ Không nhầm với checkpoint của Structured Streaming.**  
`option("checkpointLocation", ...)` trong streaming là một khái niệm **khác hẳn**: nó lưu offset và state để job streaming khôi phục được (exactly-once). Nó không phải để cắt lineage.

---

### 6. Pattern điển hình: vòng lặp


```python
spark.sparkContext.setCheckpointDir("s3a://bucket/ckpt/")

df = initial_df
for i in range(100):
    df = update(df)            # join / agg / withColumn...
    if (i + 1) % 10 == 0:      # cắt plan định kỳ
        df = df.checkpoint()
```

**Chọn tần suất checkpoint:**

- Quá dày thì tốn I/O ghi liên tục.
- Quá thưa thì plan vẫn phình to.
- Cách làm thực tế: đo thời gian mỗi vòng. Khi thấy thời gian **tăng dần theo số vòng** (dấu hiệu plan đang phình), đó là lúc cần checkpoint. Thường bắt đầu thử với khoảng 5 đến 20 vòng một lần.

**Những trường hợp nên dùng:** thuật toán lặp (PageRank, ALS, connected components, GraphFrames), vòng lặp `withColumn`/`union` nhiều lần, pipeline có hàng chục join nối tiếp nhau.

---

### 7. Khi nào KHÔNG nên checkpoint

- Pipeline ngắn, plan bình thường: checkpoint chỉ thêm I/O vô ích.
- Vấn đề thực chất là **tính lại nhiều lần** chứ không phải plan dài: hãy dùng cache.
- Plan dài do code viết chưa tốt, ví dụ gọi `withColumn` 200 lần: hãy gộp thành **một `select(...)`** trước khi nghĩ đến checkpoint.

---

### 8. Tóm tắt nhanh

- **Checkpoint = materialize dữ liệu và cắt lineage/logical plan.**
- `checkpoint()` đáng tin cậy, cần `setCheckpointDir` và storage dùng chung.
- `localCheckpoint()` nhanh nhưng **không chịu lỗi**, nên cẩn thận với dynamic allocation.
- DataFrame checkpoint **eager** theo mặc định. RDD checkpoint chỉ đánh dấu, cần một action để ghi.
- **Cache dùng để tái sử dụng, checkpoint dùng để cắt lineage.** Cache không cắt lineage.
- Luôn gán lại: `df = df.checkpoint()`.
- File checkpoint không tự xóa, nên cần chính sách dọn dẹp.
- Trong production, **write Parquet rồi read lại** thường là lựa chọn dễ kiểm soát hơn.
- Checkpoint của Structured Streaming là một khái niệm khác, không liên quan.