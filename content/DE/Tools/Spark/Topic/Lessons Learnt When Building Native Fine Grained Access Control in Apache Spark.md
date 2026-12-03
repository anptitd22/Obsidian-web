---
title: "Lessons Learnt When Building Native Fine Grained Access Control in Apache Spark"
source: "https://priceqian.substack.com/p/lessons-learnt-when-building-native?r=6arfm2&utm_campaign=post-expanded-share&utm_medium=web&triedRedirect=true"
author:
  - "[[Price Qian]]"
published: 2026-07-10
created: 2026-12-02
description: "Introduction"
tags:
  - "clippings"
---
## Introduction

Fine grained access control covers row-level and column-level data access control. A use case is typically where a data admin of a large organization applies some policies for different roles. Many systems try to rewrite a customer’s query before sending it to Spark. During the rewrite, policies are applied. The overhead of the rewrite can introduce significant latency. The project that I was involved in tries to let Spark itself enforces the policies, thus getting rid of the overhead. As a query engine, Spark handles query parsing, planning, and execution. Spark also integrates with many plugins, such as various table formats like Iceberg and Delta. These parts pose great security and correctness challenges.

When I first started, Apache Spark was the biggest code repository that I have ever touched on and I thought I needed to understand it all in order to become an expert. As I worked deeper into the field, I’ve gathered lessons in many domains of software engineering, such as performance benchmarking, debugging distributed systems, and security. I still haven’t grasped every corner of the Spark code base but I feel much more confident in taking on new initiatives. This article is especially for you if you are a new-grad and are now facing a giant code base. My overall message is don’t panic, stick with good engineering principles, and keep learning. Below are 4 lessons I’ve learnt during this journey and you can get a sense of where my message comes from. This article is also for experienced engineers trying to expand their influence to the big data world.

## Lesson 1: Performance is feature, not an afterthought

Initially my task was to build the performance benchmark infrastructure. We need regular performance tests to run our newly added code compared to vanilla Spark(baseline code without our changes) so that we can identify and fix any performance degradations quickly. Our goal was to keep the overhead from FGAC within 10%.

I thought the task was easy. I will just build something to run Spark jobs and collect metrics. It turns out that there are many variables that can impact a big data workload. Cluster size, the number of workers, encryption configurations, and even S3 has performance variances during different times of the day. They make the benchmarking results harder to interpret. When there is a difference, one has to wonder whether it’s because of other variables instead of code changes.

One term that my team said a lot during this time was “apple to apple”, meaning we should try to make most variables to be the same in a comparison run. We also run the 2 workloads at the same time to reduce impact from S3 performance variances.

We spent some time debugging the variable differences. We started by running commands in a Linux shell to run benchmarks and made several mistakes in setting the parameters. Eventually we coded all parameters into our workflow in Managed Apache Airflow(an orchestration service in AWS) and avoided manual runs.

Looking back, I’ve realized that benchmark infrastructure is itself engineering work. It was a great idea to start this work early. It took quite some effort for the benchmarking itself to be reliable. Had we started later, it would be more difficult to catch performance issues because by the time benchmarking matures, we would have had way more commits in place and they will be much harder to reason through.

## Lesson 2: Many bugs live at system boundaries

Apache Spark is marketed as a “unified engine” and supports many plug-ins. One popular plug-in is table format support. Apache Hudi, Delta Lake, and Apache Iceberg are 3 popular table formats. Each would require a set of library jars to be included during the runtime. Those integration points are where surprising failures tend to appear and cannot be caught by unit tests.

One such issue was Hudi jars went missing and testing queries failed due to ClassNotFound errors. The root cause was a recent control plane change caused Hudi jars to not get installed. This issue was caught by our integration tests. Investigation involved launching the same cluster and SSH-ing into the hosts to check installed libraries.

We also met an issue when plugging in Iceberg. As a security mechanism, we prohibited any lambda functions from being deserialized into the privileged space. The issue happened when the Iceberg library introduced a new field to a class that gets serialized. The new field is an inline lambda function.

Both issues appear outside of the core feature. They forced me to understand the boundaries of Spark. It turns out boundaries are actually a great starting place to get familiarized with. Good questions are like what interface is used to plug in these libraries and how is the interface used within Spark.

## Lesson 3: Simple security requirements often require sophisticated designs

FGAC sounded simple to me initially. But overtime I’ve come to realize its breadth and depth.

When you specify columns in your column filter, you typically want to use a string to represent a column name. But how would you represent a nested column? A column type can be a Struct which contains more fields. So you would specify a nested field in your SQL query as “select \* from name.last”. Name is a struct that contains both “first” and “last”. Can you just specify “name.last” as the column name? You can if your catalog disallows dot(.) as part of the column names but how do you handle a catalog that does allow it? Then you have to use a list. Leaf columns will be a singleton list and nested fields have multiple parts.

When column filter and row filter combine, things get funky too. We have to consider such scenarios so as to properly enforce the policies. In the AWS LakeFormation API, there is just one API called CreateDataFilter for creating both column and row filters. When you want to create a column filter, you specify the row filtering expression as TRUE, giving full access. When you want to create a row filter, you need to include all the columns. Data permissions only accumulate when you create more filters! If you grant column A first, then grant a row filtering, the entirety of column A is accessible since the first filter grants it. If you want to allow range 1 in column A and range 2 in column B, you create 2 cell filters. For each cell filter, you grant the column and at the same time, specify a row filter expression.

These seemingly simple requirements turn out to require lots of deep diving to get it right. The designs are dominated by edge cases, not happy paths. I’ve come to realize that maybe the easy-to-use technologies are actually super difficult to build and I try to appreciate the human ingenuity behind them.

## Lesson 4: Testing infrastructure shapes software quality

Spark has a wide programmatic entry point. You can use the DataFrame API in your Spark applications and there are a ton of calls you can make. There are also a big number of built-in functions within SQL queries that Spark supports. Without good test coverage, regressions can happen when you are adding a new feature.

Testing looked like supporting work but they are decisive too, especially for Spark. Functional testing with wide coverage provides confidence that the customer queries will complete successfully and correctly. Performance tests are there to ensure they complete in time. It’s way better to run them alongside development because issues can be caught early. Fixing an issue during development time is much cheaper than getting close to the release.

## Conclusion

Working on native fine-grained access control in Apache Spark changed the way I think about building infrastructure software. I initially thought most of the work would be implementing the feature itself. In reality, a large portion of the effort went into benchmarking, debugging integration issues, handling security edge cases, and building testing infrastructure. These are not separate concerns—they are all part of delivering a feature that can be trusted in production.

If you are new to a large code base, don’t feel pressured to understand everything at once. Start with the problem in front of you, learn the surrounding components as you need them, and stick to good engineering principles. Over time, the system becomes much less intimidating, and you’ll find yourself able to take on problems that once seemed out of reach.

---
### Bối cảnh: Tại sao phải làm "Native FGAC" trong Spark?

- **Cách làm cũ (Query Rewriting bên ngoài):** Các hệ thống proxy bên ngoài thường chặn câu query của user, viết lại (rewrite) câu SQL để chèn thêm điều kiện `WHERE` (lọc dòng) và `CASE WHEN` (che cột) rồi mới gửi cho Spark. Cách này làm tăng độ trễ (latency) đáng kể.
    
- **Hướng tiếp cận Native:** Ép Spark tự thực thi các policy này ngay bên trong quá trình **parsing, planning và execution** để triệt tiêu độ trễ từ bước dịch lại SQL ở bên ngoài.
    

### Tóm tắt 4 bài học kỹ thuật đắt giá

#### 1. Benchmark hiệu năng phải là tính năng cốt lõi, làm từ đầu

- **Mục tiêu:** Đảm bảo lớp bảo mật FGAC không làm chậm Spark quá **10%** so với bản gốc (vanilla Spark).
    
- **Vấn đề thực tế:** Đo hiệu năng trên hệ thống phân tán cực kỳ dễ nhiễu bởi biến số ngoại cảnh (tốc độ phản hồi của S3 thay đổi theo giờ trong ngày, cấu hình mã hóa, kích thước cụm).
    
- **Cách giải quyết:**
    
    - Chạy **song song đồng thời (concurrently)** bản Spark gốc và bản có FGAC trên cùng cấu hình (_apple-to-apple comparison_) để triệt tiêu độ nhiễu của S3.
        
    - Tự động hóa toàn bộ tham số benchmark bằng **Apache Airflow** thay vì chạy tay bằng lệnh shell dễ sai sót.
        

#### 2. Lỗi nghiêm trọng nhất nằm ở "vùng biên" tích hợp (System Boundaries)

Spark là engine hợp nhất hỗ trợ nhiều plugin định dạng bảng như **Apache Iceberg, Delta Lake, Hudi**. Các điểm giao tiếp này thường tạo ra lỗi không thể bắt được bằng Unit Test thông thường:

- **Lỗi thiếu thư viện khi triển khai:** Thay đổi ở tầng Control Plane làm thiếu file JAR của Hudi, gây lỗi `ClassNotFound` khi chạy thật.
    
- **Xung đột giữa Bảo mật và Serialization (Rất hay gặp với Iceberg):** Để chống tấn công thực thi mã từ xa, team cấm giải tuần tự hóa (deserialize) các hàm **Lambda** trong vùng đặc quyền (privileged space). Tuy nhiên, bản cập nhật mới của thư viện Iceberg lại vô tình thêm một trường chứa inline lambda function vào class được serialize, làm gãy toàn bộ luồng chạy.
    

#### 3. Yêu cầu bảo mật đơn giản nhưng thiết kế cực kỳ phức tạp (Edge Cases)

- **Bài toán cột lồng nhau (Nested Struct Columns):** Khi phân quyền trên kiểu dữ liệu `Struct` (ví dụ `name.first`, `name.last`), không thể lưu tên cột dạng chuỗi `"name.last"` vì một số Catalog cho phép dấu chấm (`.`) nằm trong tên cột bình thường. Giải pháp buộc phải biểu diễn đường dẫn cột dưới dạng **mảng/danh sách (List)** như `["name", "last"]`.
    
- **Sự chồng chéo giữa Column Filter và Row Filter (Cell-level Security):**
    
    - Quyền trong các hệ thống như AWS Lake Formation mang tính **cộng dồn (accumulative)**.
        
    - Nếu bạn cấp quyền xem toàn bộ `Cột A` trước, sau đó mới tạo thêm một rule lọc dòng cho `Cột A`, thì user vẫn xem được **toàn bộ Cột A** (do rule đầu tiên đã mở toàn quyền).
        
    - Muốn giới hạn "vùng 1 của Cột A và vùng 2 của Cột B", bắt buộc phải tạo **2 Cell Filter độc lập** (mỗi filter vừa chỉ định cột, vừa gắn kèm biểu thức lọc dòng ngay trong một định nghĩa duy nhất).
        

#### 4. Hạ tầng kiểm thử (Testing Infrastructure) quyết định chất lượng

- Vì Spark có bề mặt API cực rộng (DataFrame API bằng Python/Scala/Java + hàng trăm hàm SQL tích hợp), việc thêm lớp kiểm tra quyền vào Catalyst Optimizer rất dễ gây lỗi hồi quy (regression) làm hỏng các câu query hợp lệ.
    
- Việc đầu tư xây dựng bộ test phủ rộng ngay song song với quá trình viết code giúp phát hiện lỗi sớm với chi phí thấp hơn nhiều so với lúc cận ngày release.