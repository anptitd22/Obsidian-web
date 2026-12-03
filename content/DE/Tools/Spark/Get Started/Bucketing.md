---
title: Bucketing
source: https://hieutm.hashnode.dev/bucketing-trong-spark-sql
author:
  - "[[Minh Hiếu]]"
published: 2022-12-12
created: 2026-12-01
description: Hi mọi người, mình có đọc một số tài liệu về kỹ thuật tối ưu hóa hiệu năng khi làm việc với Spark, một trong những trường hợp hay gặp phải là khi join các…
tags:
  - clippings
---
![Bucketing trong Spark SQL](https://cdn.hashnode.com/res/hashnode/image/upload/v1669879539877/NMz3obR7m.jpeg)

Hi mọi người, mình có đọc một số tài liệu về kỹ thuật tối ưu hóa hiệu năng khi làm việc với Spark, một trong những trường hợp hay gặp phải là khi join các bảng lớn với nhau, hay khi tổng hợp dữ liệu thì diễn ra khá lâu. Vì vậy để giải quyết vấn đề trên có 1 kỹ thuật gọi là bucketing. Buketing là một tính năng mới xuất hiện từ phiên bản Spark 2.3.

Rất nhiều tài liệu giải thích cơ bản về bucketing, hy vọng rằng bài viết này sẽ giúp các bạn nhìn nhận nhiều khía cạnh khác nhau, cách nó hoạt động, phát triển theo thời gian, và quan trọng là làm sao sử dụng nó một cách hiệu quả nhất.

Chúng ta sẽ nhìn nhận bucketing ở 2 phía khác nhau - data analyst, những người sử dụng data thông thường và data engineer, những người chịu trách nhiệm chuẩn bị, xử lý dữ liệu.

## Bucketing là gì?

Bucketing trong Spark là một cách tổ chức lại data trong hệ thống lưu trữ nó được tận dụng để tối ưu hóa và nâng cao hiệu năng khi thực hiện các câu query. Sự hiệu quả này liên quan đến việc tránh shuffle trong các câu query với việc join và aggregations.

Shuffle là gì? Các câu query khi sử dụng merg-sort join, hash-join hay các function aggregations hoặc window, Spark luôn yêu cầu data phải được phân vùng (partition) bằng joining/grouping keys. Cụ thể, tất cả các row có cùng giá trị joining/grouping key phải nằm trong cùng một partition. Để thực hiện điều này, Spark phải phân vùng lại (repartition) data, Spark di chuyển data từ executor này sang executor khác - Việc này gọi là shuffle.

Với bucketing, chúng ta có thể shuffle dữ liệu trước và lưu trạng thái shuffle. Khi đọc data từ hệ thống, Spark sẽ nhận biết các trạng thái này và sẽ không shuffle lần nữa.

## Cách bucketing cho data

Để thực hiện việc bucketing, *SPARK API* có function *bucketBy*:

- n: Là số bucket được tạo. Lựa chọn số bucket cũng là một cách khá khó khăn, chúng ta cần tính toán dựa trên kích thước của toàn tập dữ liệu cũng như số lượng và kích thước các file được tạo (chúng ta sẽ thảo luận ở phía bên dưới).
- Việc không tính toán hợp lý số lượng bucket có thể dẫn đến rất nhiều file được tạo ra và có thể cần phân vùng lại khi thực hiện write (vấn đề này sẽ thảo luận ở dưới).

## Phân tán data ở các bucket

Spark sử dụng hàm băm (hash function) để thực hiện bucketing trên các field. Giá trị của các filed sau khi băm là hash value. Sau đó lấy *modulo* (số dư) của phép chia hash value với n (số bucket). Ví dụ: Sau khi thực hiện hash function chúng ta nhận được các giá trị (1, 2, 3, 4, 5, 6) và chúng ta muốn tạo 4 bucket, vì thế sẽ tính module với 4.

Giá trị sau khi tính sẽ tương ứng với số nhóm. Như vậy với 6 giá trị chúng ta đã phân ra được 4 bucket

`(1, 2, 3, 4, 5, 6 ) -> (1, 2, 3, 0, 1, 2)`

Thực tế Spark không sử dụng modulo đơn giản như vậy. Mà sử dụng positive modulo để đảm bảo rằng giá trị sau khi tính là dương như sau:

Vì thế khi bucket nhận giá trị âm thì sẽ cộng thêm n (số bucket) và tính lại modulo sẽ không âm nữa. Giả sử rằng giá trị sau khi hash là -9 và chúng ta muốn tính toán giá trị này thuộc bucket nào:

Vậy giá trị -9 sẽ thuộc về bucket số 3.

Hash function mà Spark đang sử dụng là thuật toán Murmur 3. Chúng ta thực hiện trên Datafame:

Ví dụ trên chúng ta sẽ phân tán dữ liệu theo cột id vào 8 bucket. Lưu ý *pmod* là 1 hàm không có sẵn trong pyspark nhưng có trong SQL và *expr* là hàm để thực hiện các câu query SQL.

## Ưu Điểm của Bucketing

Mục đích của việc bucketing là tăng tốc độ và hiệu suất câu query. Có 2 trường hợp mà bucketing hay dùng, thứ nhất tránh việc shuffle khi thực hiện join và aggregation, thứ hai là giảm thời gian I/O tính năng này gọi là bucket pruning. Hãy xem chi tiết cách tối ưu hóa 2 vấn đề trên.

### Shuffle-free join

Nếu bạn join 2 bảng có số lượng bản ghi lớn, lúc này Spark sẽ yêu cầu dữ liệu 2 bảng phải được phân tán trên cụm cùng 1 cách (theo join key) vì thế sẽ xảy ra việc shuffle lại dữ liệu trước khi join. Hãy xem ví dụ dưới đây bạn có thể thấy shuffle xuất hiện trong *Exchange* của Query Plan.

Excution plan sẽ như này:

![image.png](https://cdn.hashnode.com/res/hashnode/image/upload/v1669956550821/rDrgH39MD.png)

Như ảnh trên ta sẽ thấy ở mỗi nhánh join luôn thực hiện *Exchange* (tức Shuffle).

Tuy nhiên nếu 2 bảng được thực hiện bucketing cùng join key, và cùng số lượng bucket thì Spark sẽ chỉ cần đọc dữ liệu từ cluster mà không cần thực hiện shuffle:

![image.png](https://cdn.hashnode.com/res/hashnode/image/upload/v1670210177034/Hej0L91nn.png)

### One-side suffle-free join (shuffle một bên)

Chuyện gì xảy ra nếu như 1 bảng được bucket và 1 bảng thì không. Thực tế việc này phụ thuộc vào số lượng bucket và số shuffle partition. Nếu số lượng bucket lớn hơn hoặc bằng số lượng shuffle partition thì Spark chỉ shuffle bảng không được bucket. Nếu số lượng bucket nhỏ hơn số lượng shuffle partition thì Spark vẫn shuffle cả 2 bảng. Theo mặc định, số partition là 200, chúng ta có thể tùy chỉnh một cách hợp lý:

Nếu số shuffle partition ban đầu 200, giả sử rằng một bảng được bucketing (*table A*) với 50 bucket và bảng còn lại (*table B*) không được bucketing. Lúc đó, Spark sẽ shuffle cả các bảng và partition các bảng thành 200.

Để giảm thiểu việc shuffle cũng như tận dụng bảng A được bucketing, chúng ta có 2 lựa chọn:

- *Set số shuffle partition bằng hoặc nhỏ hơn số bucket ở bảng A:*
- *Hoặc chúng ta có thể repartition bảng B thành 50 partition bằng cách sau:*Cả 2 cách trên đều chỉ thực hiện shuffle-free một bên.

### Các bảng khác số lượng bucket

Trong trường hợp các bảng join đều được bucketing nhưng số lượng bucket khác nhau. Tùy thuộc từng version Spark khác nhau mà xảy ra các vấn đề khác nhau. Ở version Spark 3.1.1 một số cải tiến đáng kể trong đó có liên quan đến bucketing.

Trước Spark 3.1.1, vấn đề này tương tự như trường hợp một table được bucketing và còn lại thì không. Hay việc shuffle phụ thuộc vào số bucket và số shuffle partition. Nếu số partition nhỏ hơn số bucket thì sẽ xảy ra shuffle một bên. Ví dụ nếu table A có 50 bucket và table B có 100 bucket và số shuffle partition mặc định là 200 thì trong trường hợp này cả 2 bảng sẽ bị shuffle thành 200 partition. Tuy nhiên nếu số lượng shuffle partition được set là 100 hoặc nhỏ hơn thì chỉ bảng A sẽ được shuffle thành 100 partition. Tương tự chúng ta có thể repartition một trong các bảng theo số bucket bảng kia khi đó việc shuffle chỉ xảy ra một lần.

Trong Spark 3.1.1, một tính năng mới xuất hiện là Spark có thể phân lại số bucket ở table có số bucket lớn hơn thành số bucket ở table có số bucket nhỏ hơn nếu chúng là bội của nhau. Tính năng này mặc định là *false* muốn sử dụng ta chuyển *spark.sql.bucketing.coalesceBucketsInJoin.enabled* thành *true*. Khi ta kích hoạt tính năng này ở ví dụ trên khi table A có 50 bucket và table B là 100 bucket. Lúc đó Spark tự động chuyển table thành 50 bucket và sẽ không xảy ra trường hợp shuffle trước khi join.

### Sort

![image.png](https://cdn.hashnode.com/res/hashnode/image/upload/v1670400455793/sPb-iCcV-.png)

Thuật toán mà Spark SQL thường xuyên dùng khi join nhất là sort-merge join, nghe đến sort là sẽ biết rằng phải sort table. Trong quá trình join 2 bảng, trước khi merge lại với nhau, sẽ có 1 bước sort table. Khi join hai bảng lớn việc thực hiện cả shuffle và sort rất mất thời gian. Liệu ta có thể loại bỏ việc sort này không?. Chúng ta có thể sử dụng *sortBy* sau *bucketBy* để sắp xếp table theo bucket và tận dụng điều này khi join. Tuy nhiên nhiều trường hợp phức tạp hơn xảy ra.

Trước Spark 3.0, việc *Sort* sẽ bỏ qua nếu như mỗi bucket được lưu tương ứng với một file. Trong trường hợp này, Spark đảm bảo rằng data sẽ được sort sau khi đọc từ cluster và khi merge sẽ ko phải thực hiện sort nữa hay còn gọi là *Sort-free*. Nếu như mỗi bucket được lưu ở nhiều file thì lúc này thì Spark không thể đảm bảo data được sort khi đọc lên, và vẫn xảy ra việc sort khi merge. (*Xem phần dưới để xem cách lưu mỗi bucket tương ứng mỗi file*)

Ở Spark 3.0, *Sort* sẽ được thực hiện ngay cả khi chỉ có một file lưu một bucket. Lý do việc check tất cả các file chứa một bucket là rất tốn kém nếu như có rất rất nhiều file. Vì thế Spark quyết định không check nữa và phải thực hiện việc Sort trong plan join. Tuy nhiên ở version này, Spark giới thiệu một tính năng mới có thể cho phép chúng ta thực hiện việc check hay không bằng thiết lập *spark.sql.legacy.bucketedTableScan.outputOrdering* nếu là *True* thì sẽ thực hiện và *False* thì không.

### Shuffle-free aggregations

Tương tự như việc join, aggregation cũng yêu cầu shuffle dữ liệu cho các query:

Nếu bảng A được bucketing bằng "user\_id" thì việc shuffle sẽ không được thực hiện.

### Bucket pruning

Bucket pruning là một tính năng được giới thiệu ở version 2.4, mục đích của nó là giảm việc I/O nếu chúng ta sử dụng filter trên các field mà được bucketing. Một ví dụ về filter mà ta hay sử dụng:

Nếu như table không được bucket, Spark sẽ phải đọc toàn bộ table và tìm kiếm row theo điều kiện filter nếu như dữ liệu rất lớn, thì nhiều task sẽ được thực thi và dẫn đến mất nhiều thời gian. Nếu như table được bucketing, thì Spark sẽ biết chính xác row này thuộc bucket nào (Spark sẽ tính số bucket bằng hash function với modulo) và chỉ tìm kiếm các file từ bucket tương ứng. Vậy làm thế nào mà Spark biết được file nào thuộc bucket nào?. Các file name đều có cấu trúc cụ thể chứa thông tin về bucket cũng như task mà file đó lưu:

![image.png](https://cdn.hashnode.com/res/hashnode/image/upload/v1670406788541/wxDKf7G7y.png)

Bucket pruning có thể dẫn đến việc tăng tốc I/O nếu như bảng rất lớn.

## Nhược điểm của việc bucketing

## Bucketing từ góc nhìn của data analyst

Data Analyst luôn muốn truy vấn dữ liệu trong điều kiện lý tưởng nhất, không quan tâm table được lưu trữ trong data lake như thế nào. Nhưng không phải lúc nào việc truy vấn cũng lý tưởng vì thế đôi khi hiểu chi tiết về table có thể giúp DA thực thi nhanh hơn, đạt được kết quả tốt hơn. Ít nhất có thể kiểm tra xem bucketing có được sử dụng để tối ưu trong câu query hay không.

**Kiểm tra xem một bảng có được bucket hay không**

![image.png](https://cdn.hashnode.com/res/hashnode/image/upload/v1670835642357/-e9SHamQZ.png)

Từ kết quả truy vấn ta có thể thấy thông tin bucket của table, số lượng bucket và các field bucket.

**Kiểm tra bucket có được sử dụng trong query hay không**

Theo mặc định, bucketing luôn kích hoạt, nếu bạn không chắc chắn có thể kiểm tra bằng cách sau:

```
spark.conf.get("spark.sql.sources.bucketing.enabled")
```

Nếu kết quả trả về là *True* bucketing được sử dụng trong query.

## Can i help Spark?

Trước phiên bản Spark 3.0 nếu 2 table được bucketing ở 2 column khác tên khi join với nhau ta phải đổi tên column để cùng tên lúc đó bucketing sẽ không làm việc. Ví dụ *tableA* bucketing bởi *user\_id*, và *tableB* bucketing bởi *userId*, nếu ta đổi tên column *user\_id* thành *userId* của *tableA* để join với *tableB* với joining key là *userId* thì bucketing sẽ không làm việc:

Để bucketing làm việc chúng ta cần giữ tên column như ban đầu:

Vấn đề này đã được fix vào phiên bản Spark 3.0, bucketing vẫn làm việc khi chúng ta đổi tên column.

Một vấn đề khác chúng ta cần để ý đó là 2 join column được bucket cùng tên nhưng khác type. Ví dụ *tableA* được bucket bởi *user\_id* có type là *Int*, *tableB* được bucket bởi *user\_id* có type là *Long*. Cả 2 có số bucket là 50. Khi join với nhau, do khác type Spark sẽ loại bỏ thông tin về bucketing và thực hiện shuffle. Chúng ta có thể giúp Spark chỉ thực hiện shuffle một bên (One-side suffle-free) bằng cách sau:

Chúng ta sẽ convert data\_type cùng giống nhau, sau đó repartition table được thay đổi cùng số partition đối với bảng kia. Lúc này shuffle sẽ chỉ thực hiện bên phía table được repartition, table còn lại thì không. Trường hợp này tương đương với trường hợp 1 bảng được bucketing và một bảng không.

Vấn đề cuối trong phần này là trường hợp sử dụng udf trong join query. UDF sẽ loại bỏ thông tin về bucketing. Nếu sử dụng udf trước khi join thì sẽ dẫn đến trường hợp tương tự một bảng được bucketing bảng còn lại thì không. Lúc này cả 2 bảng sẽ bị shuffle, chúng ta phải repartition số shuffle partition bằng số bucket thì chỉ có một bảng bị shuffle:

## About the author

- [Minh Hiếu](https://hashnode.com/@hieutm17)
	I am a Big Data Engineer at MSB (Vietnam Maritime Commercial Joint Stock Bank)

## More from this blog

- 	### [Kiến trúc lưu trữ StarRocks](https://hieutm.hashnode.dev/ki-n-tr-c-l-u-tr-starrocks)
	[
	Một bảng StarRocks không phải là một file. Nó là sáu tầng lồng vào nhau, và mỗi tầng giải quyết một bài toán khác nhau. Hiểu được sáu tầng này là hiểu vì sao StarRocks nhanh — và vì sao đôi khi nó chậ
	Oct 1, 2026 18 min read
	](https://hieutm.hashnode.dev/ki-n-tr-c-l-u-tr-starrocks)
- 	### [Slot Sharing và Operator Chaining trong Flink: Flink tối ưu job của bạn như thế nào](https://hieutm.hashnode.dev/slot-sharing-v-operator-chaining-trong-flink-flink-t-i-u-job-c-a-b-n-nh-th-n-o)
	[
	Bài viết dành cho người mới bắt đầu với Apache Flink, nhưng đã có nền tảng về xử lý dữ liệu phân tán. Khi bạn submit job Flink đầu tiên và mở Web UI lên, sẽ có vài thứ khiến bạn bối rối. Bạn viết pip
	Sep 10, 2026 13 min read
	](https://hieutm.hashnode.dev/slot-sharing-v-operator-chaining-trong-flink-flink-t-i-u-job-c-a-b-n-nh-th-n-o)
- 	### [Catalog-Managed Tables: Bước tiến hóa tiếp theo của Delta Lake](https://hieutm.hashnode.dev/catalog-managed-tables-b-c-ti-n-h-a-ti-p-theo-c-a-delta-lake)
	[
	Khi catalog không còn là một lớp metadata bên ngoài, mà trở thành trung tâm điều phối thực sự của lakehouse. Trong vài năm trở lại đây, hệ sinh thái dữ liệu đang dịch chuyển mạnh mẽ về phía mô hình c
	May 20, 2026 14 min read
	](https://hieutm.hashnode.dev/catalog-managed-tables-b-c-ti-n-h-a-ti-p-theo-c-a-delta-lake)
- 	### [Kafka MirrorMaker](https://hieutm.hashnode.dev/kafka-mirrormaker)
	[
	MirrorMaker là tool trong Apache Kafka được thiết kế để replicate và streaming data giữa các cụm kafka. Nó giúp đồng bộ giữa các cụm để đảm bảo khả năng chịu lỗi, cân bằng tải, và truyền dữ liệu. Phiên bản thứ nhất của MirrorMaker dựa trên producer v...
	Apr 22, 2024 5 min read
	](https://hieutm.hashnode.dev/kafka-mirrormaker)