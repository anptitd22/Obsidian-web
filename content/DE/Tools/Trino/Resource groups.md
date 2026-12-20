### 1. Resource group là gì?

Resource group là **cơ chế chia và giới hạn tài nguyên của cluster giữa các nhóm query**: bao nhiêu query được chạy cùng lúc, được dùng bao nhiêu bộ nhớ, CPU, dữ liệu quét, và query nào được ưu tiên chạy trước.

**Ví dụ thực tế:** pipeline ETL ban đêm không được để query ad-hoc của analyst chiếm hết tài nguyên, và một user cũng không được chiếm toàn bộ cluster.

#### 4 nguyên tắc cốt lõi

1. **Mỗi query thuộc đúng 1 group** và tiêu tài nguyên của group đó **cùng mọi group cha** phía trên nó.
2. **Hết tài nguyên thì query mới phải xếp hàng (queue)**, query đang chạy **không bị giết**.
    - Ngoại lệ: hàng đợi đã đầy (`maxQueued`) thì query mới **bị từ chối**.
3. **Các group xếp thành cây.** Một group **hoặc có group con, hoặc nhận query, không được làm cả hai**. Chỉ group lá mới chứa query.
4. **Selector** là bộ quy tắc quyết định query nào vào group nào.

```
global                  ← group cha: giới hạn tổng
 ├── adhoc              ← group cha
 │    └── ${USER}       ← group lá: query nằm ở đây
 └── pipeline
      └── pipeline_${USER}
```

---

### 2. Hai cách lưu cấu hình (manager)

Bước chung: tạo file `etc/resource-groups.properties` và chọn manager.

#### 2.1. File manager (JSON)

properties

```properties
resource-groups.configuration-manager=file
resource-groups.config-file=etc/resource-groups.json
```

- File JSON **chỉ cần nằm trên coordinator**.
- Đường dẫn có thể là tuyệt đối hoặc tương đối so với thư mục data của Trino.

#### 2.2. Database manager (MySQL / PostgreSQL / Oracle)

properties

```properties
resource-groups.configuration-manager=db
resource-groups.config-db-url=jdbc:mysql://localhost:3306/resource_groups
resource-groups.config-db-user=username
resource-groups.config-db-password=password
```

- Dùng 3 bảng: `resource_groups_global_properties`, `resource_groups`, `selectors`. Trino **tự tạo bảng** nếu chưa có.
- **Tự nạp lại mỗi giây**, nên sửa cấu hình mà **không cần restart**.
- Cột `environment` được so với `node.environment` của cluster, nhờ vậy **nhiều cluster có thể dùng chung một database** cấu hình.
- Selector được xét theo **`priority` giảm dần** (số lớn xét trước).

|Property|Ý nghĩa|Mặc định|
|---|---|---|
|`resource-groups.refresh-interval`|Bao lâu nạp lại cấu hình từ DB một lần|`1s`|
|`resource-groups.max-refresh-interval`|Nếu nạp lỗi liên tục, cluster vẫn nhận query với cấu hình cũ trong tối đa bao lâu|`1h`|
|`resource-groups.exact-match-selector-enabled`|Bật thêm bảng `exact_match_source_selectors` để khớp tên chính xác (thay vì regex)|`false`|

| |File|Database|
|---|---|---|
|Sửa cấu hình|Sửa file JSON|Sửa bảng, tự áp dụng sau khoảng 1 giây|
|Phù hợp|Cấu hình ít thay đổi|Cần thay đổi thường xuyên, quản lý nhiều cluster|

---

### 3. Thuộc tính của một group

#### 3.1. Bắt buộc

|Thuộc tính|Ý nghĩa|
|---|---|
|`name`|Tên group. Có thể là **template** như `${USER}`|
|`maxQueued`|Số query **tối đa được xếp hàng**. Vượt mức này thì query mới **bị từ chối**|
|`hardConcurrencyLimit`|Số query **tối đa được chạy cùng lúc**|

#### 3.2. Giới hạn tài nguyên (tùy chọn)

| Thuộc tính                  | Ý nghĩa                                                                                                                                                                                            |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `softMemoryLimit`           | Bộ nhớ phân tán tối đa (ví dụ `1GB` hoặc `10%` cluster). Vượt mức thì query **mới** phải chờ                                                                                                       |
| `softCpuLimit`              | Thời gian CPU trong một chu kỳ. Vượt mức thì group **bị phạt giảm số query được chạy**. Bắt buộc phải khai báo kèm `hardCpuLimit`                                                                  |
| `hardCpuLimit`              | Thời gian CPU tối đa trong một chu kỳ                                                                                                                                                              |
| `hardPhysicalDataScanLimit` | Lượng dữ liệu được quét tối đa trong một chu kỳ (giá trị tuyệt đối, ví dụ `10GB`). Vượt mức thì query mới phải chờ                                                                                 |
| `softConcurrencyLimit`      | Ngưỡng "mềm" về số query chạy cùng lúc. Vượt ngưỡng này, group chỉ được chạy thêm query khi **các group ngang hàng không cần slot** (không có ai đủ điều kiện, hoặc tất cả đều đã vượt ngưỡng mềm) |

👉 **"Soft" và "hard":** hard là trần tuyệt đối. Soft là ngưỡng mà sau khi vượt qua thì group **mất quyền ưu tiên** hoặc **bị chặn query mới**.

👉 **Chu kỳ** của CPU và data scan được đặt ở **global properties** (mục 6).

#### 3.3. Lập lịch và khác

|Thuộc tính|Ý nghĩa|
|---|---|
|`schedulingPolicy`|Cách chọn query hoặc group con nào chạy tiếp (xem mục 4)|
|`schedulingWeight`|Trọng số của group con, dùng với `weighted` và `weighted_fair`. Mặc định `1`|
|`jmxExport`|Xuất thống kê ra JMX để giám sát. Mặc định `false`|
|`subGroups`|Danh sách group con|

---

### 4. Chính sách lập lịch (`schedulingPolicy`)

Chính sách này quyết định **khi có slot trống thì query nào được chạy tiếp**.

|Chính sách|Cách chọn|Dễ hiểu là|
|---|---|---|
|**`fair`** _(mặc định)_|Query trong hàng đợi chạy theo FIFO. Các group con **lần lượt** đến lượt|Xếp hàng, chia phiên đều nhau|
|**`weighted_fair`**|Chọn group con đang chạy **ít nhất so với phần nó đáng được hưởng** (tính theo `schedulingWeight`)|Ai đang thiệt nhất thì được ưu tiên|
|**`weighted`**|Chọn **ngẫu nhiên có trọng số**: query theo `query_priority`, group con theo `schedulingWeight`|Bốc thăm, ai trọng số cao thì có nhiều vé hơn|
|**`query_priority`**|Chọn **nghiêm ngặt theo `query_priority`**. Mọi group con cũng phải dùng chính sách này|Ai ưu tiên cao thì chạy trước, tuyệt đối|

**Ví dụ về trọng số:** `pipeline` có weight 350, `adhoc` có weight 150, tổng là 500. Khi có tranh chấp, khoảng **70%** query được chạy thuộc về pipeline và **30%** thuộc về adhoc. Nếu cả hai để weight 1 thì mỗi bên được khoảng 50%.

Người dùng đặt độ ưu tiên cho query của mình như sau:

sql

```sql
SET SESSION query_priority = 10;
```

---

### 5. Selector: định tuyến query vào group

#### 5.1. Các tiêu chí khớp

|Tiêu chí|Khớp với|Kiểu|
|---|---|---|
|`user`|Username **hiện tại** của session|Regex|
|`originalUser`|Username **trước khi** đổi bằng `SET SESSION AUTHORIZATION`|Regex|
|`authenticatedUser`|User **đã xác thực** với hệ thống, không bao giờ đổi|Regex|
|`userGroup`|Từng group mà user thuộc về|Regex|
|`source`|Chuỗi source do client gửi lên|Regex|
|`queryText`|Nội dung câu SQL|Regex|
|`queryType`|Loại query (bảng bên dưới)|Chuỗi|
|`clientTags`|Danh sách tag. Query phải có **đủ tất cả** tag trong danh sách|Danh sách|
|`group` _(bắt buộc)_|Group đích|Chuỗi|

**Phân biệt 3 loại user.** Giả sử `foo` đăng nhập rồi chạy `SET SESSION AUTHORIZATION 'bar'`:

- `user` = `bar`
- `originalUser` = `foo`
- `authenticatedUser` = `foo` (luôn là người thật sự đăng nhập)

Muốn chặn chuyện "đổi user để lách giới hạn" thì dùng `authenticatedUser`.

#### 5.2. Các giá trị `queryType`

|Giá trị|Gồm|
|---|---|
|`SELECT`|SELECT|
|`EXPLAIN`|EXPLAIN (không gồm EXPLAIN ANALYZE)|
|`DESCRIBE`|DESCRIBE, SHOW …|
|`INSERT`|INSERT, CREATE TABLE AS, REFRESH MATERIALIZED VIEW|
|`UPDATE` / `MERGE` / `DELETE` / `ANALYZE`|Đúng như tên|
|`DATA_DEFINITION`|CREATE, ALTER, DROP, quyền, session, transaction…|
|`ALTER_TABLE_EXECUTE`|`ALTER TABLE … EXECUTE`|

💡 **Mẹo:** nên đưa `DATA_DEFINITION` vào một group riêng. Ví dụ `system.runtime.kill_query()` cần chạy ngay, **không được xếp hàng chờ** sau chính query mà nó định giết.

#### 5.3. Quy tắc khớp

- Trong **một selector**, mọi tiêu chí được nối bằng **AND**, phải khớp hết.
- **Giữa các selector**, xét từ trên xuống (file) hoặc theo `priority` giảm dần (DB). **Selector đầu tiên khớp sẽ được dùng.**
- Vì vậy luôn đặt **selector bắt-tất-cả (catch-all) ở cuối**.

#### 5.4. Template và biến

- `${USER}`: tên user gửi query.
- `${SOURCE}`: source của query.
- **Biến tự đặt tên** bằng named group của regex, ví dụ `(?<toolname>.*)` rồi dùng `${toolname}` trong tên group.

Template giúp **tự động tạo group con cho từng user hoặc từng công cụ** mà không phải khai báo trước.

#### 5.5. Client gửi `source` và `clientTags` thế nào?

|Client|source|clientTags|
|---|---|---|
|CLI|`--source`|`--client-tags`|
|JDBC|property `source`|property `clientTags`|

---

### 6. Global properties

|Thuộc tính|Ý nghĩa|
|---|---|
|`cpuQuotaPeriod`|Chu kỳ tính hạn mức CPU (ví dụ `1h`)|
|`physicalDataScanQuotaPeriod`|Chu kỳ tính hạn mức dữ liệu quét|

---

### 7. Phân tích ví dụ trong tài liệu

#### 7.1. Cây group

```
global  (tối đa 100 query chạy, 1000 chờ, 80% RAM, quét 50TB/giờ, weighted)
 ├── data_definition         chạy 5,  weight 1
 ├── adhoc                   chạy 50, weight 10
 │    ├── other              chạy 2,  weighted_fair
 │    │    └── ${USER}       chạy 1, chờ 100, quét 10GB/giờ
 │    └── bi-${toolname}     chạy 10, weighted_fair
 │         └── ${USER}       chạy 3, chờ 10
 └── pipeline                chạy 45, weight 1
      └── pipeline_${USER}   chạy 5

admin   (chạy 50, 100% RAM, query_priority)   ← group gốc riêng, ngoài global
```

#### 7.2. Selector (xét từ trên xuống)

|#|Điều kiện|Vào group|
|---|---|---|
|1|`user = bob`|`admin`|
|2|`originalUser = bob`|`admin`|
|3|`authenticatedUser = bob`|`admin`|
|4|`userGroup = admin`|`admin`|
|5|source chứa `pipeline` **và** là DDL|`global.data_definition`|
|6|source chứa `pipeline`|`global.pipeline.pipeline_${USER}`|
|7|source khớp `jdbc#(?<toolname>.*)` **và** có tag `hipri`|`global.adhoc.bi-${toolname}.${USER}`|
|8|_(không điều kiện, bắt tất cả)_|`global.adhoc.other.${USER}`|

#### 7.3. Chạy thử định tuyến

|Query|Khớp selector|Group|
|---|---|---|
|bob chạy SELECT|#1|`admin`|
|bob đổi session sang alice rồi chạy|#2|`admin` (vẫn nhận ra là bob)|
|user an, source `airflow-pipeline`, `CREATE TABLE`|#5|`global.data_definition`|
|user an, source `airflow-pipeline`, SELECT|#6|`global.pipeline.pipeline_an`|
|user kayla, source `jdbc#powerfulbi`, tag `hipri, fast`|#7|`global.adhoc.bi-powerfulbi.kayla`|
|user kayla, source `jdbc#powerfulbi`, **không có** tag `hipri`|#8|`global.adhoc.other.kayla`|
|user minh chạy từ CLI|#8|`global.adhoc.other.minh`|

#### 7.4. Chính sách mà cấu hình này tạo ra

- **Admin** (bob hoặc thuộc group admin): tối đa 50 query, chạy theo `query_priority`. Đổi session user cũng không thoát được nhóm admin.
- **Toàn bộ người còn lại**: tối đa **100** query chạy cùng lúc.
    - DDL của pipeline: tối đa 5, FIFO.
    - Pipeline thường: tổng 45, mỗi user 5, FIFO.
    - Công cụ BI có tag `hipri`: mỗi tool 10, mỗi user 3. Khi tranh chấp, user đang chạy ít nhất được slot tiếp theo (`weighted_fair`), nên công bằng giữa các user.
    - Còn lại: mỗi user 1 query chạy, quét tối đa 10GB mỗi giờ.

⚠️ **Điểm đáng chú ý:** `adhoc` có `maxQueued: 1`, `other` cũng `maxQueued: 1`. Các group cha này giới hạn **tổng số query đang chờ trong cả nhánh con**, nên dù group lá `${USER}` cho chờ 100, hàng đợi thực tế của nhánh có thể bị chặn ở mức group cha. Khi tự cấu hình, nhớ kiểm tra giới hạn của **mọi tầng cha**, vì query phải thỏa giới hạn của tất cả các tầng.

#### 7.5. Cấu hình bằng database

Logic giống hệt bản JSON, chỉ khác cách khai báo:

- Mỗi dòng trong `resource_groups` là một group. Quan hệ cha-con được thể hiện qua cột `parent` (ID của group cha).
- Group con dùng template trùng tên (ví dụ hai group `${USER}`) phải phân biệt bằng **ID cha**.
- Bảng `selectors` dùng `priority` thay cho thứ tự: 6 (bob) > 5 (admin) > 4 (DDL) > 3 (pipeline) > 2 (BI) > 1 (catch-all).