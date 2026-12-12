### 1. Tổng quan User-Defined Function (UDF) trong Trino

- **Khái niệm:** UDF là hàm vô hướng (_scalar function_) do người dùng tự định nghĩa từ ứng dụng client, nhận tham số đầu vào và trả về **một giá trị duy nhất** (hoạt động tương tự các hàm built-in). Ngoài SQL và Python, nhà phát triển cũng có thể viết hàm bằng Java và triển khai dưới dạng plugin.
    
- **Hai phạm vi khai báo:**
    
|**Loại UDF**|**Cách khai báo & Quản lý**|**Phạm vi & Đặc điểm**|
|---|---|---|
|**Inline UDF**|Khai báo trong khối `WITH FUNCTION ...` ngay đầu câu query.|Chỉ tồn tại trong đúng câu query đó. Tên không được chứa dấu chấm (`.`), có thể khai báo nhiều hàm cách nhau bằng dấu phẩy (hàm sau gọi được hàm trước) và có thể **ghi đè (mask)** hàm built-in trùng tên.|
|**Catalog UDF**|Dùng lệnh `CREATE FUNCTION`, `DROP FUNCTION`, `SHOW FUNCTIONS`.|Lưu trữ lâu dài để dùng lại ở nhiều query. Hiện hỗ trợ lưu trên **Hive** và **Memory** connector (nên dùng Memory connector để test nhanh). Gọi qua tên đầy đủ `catalog.schema.ten_ham` hoặc cấu hình `sql.default-function-catalog`, `sql.default-function-schema` và `sql.path` để gọi ngắn gọn.|

### 2. Khuyến nghị tối ưu hiệu năng (Best Practices)

- **Khai báo xử lý NULL:** Nên thêm đặc tính `RETURNS NULL ON NULL INPUT` nếu hàm không có logic xử lý riêng cho giá trị `NULL`. Mặc định Trino dùng `CALLED ON NULL INPUT` (vẫn chạy hàm ngay cả khi đầu vào là `NULL`), gây lãng phí tài nguyên.
    
- **Tránh tạo mảng hoặc nối chuỗi trong vòng lặp:** Mỗi lần lặp sẽ tạo ra một mảng/chuỗi mới trong RAM và copy toàn bộ dữ liệu cũ sang, tạo áp lực lớn cho bộ nhớ và Garbage Collection. Nên thay thế bằng **lambda expression**.
    
- **Giới hạn thời gian chạy:** Trino có cơ chế kiểm soát runtime; nếu một query chứa UDF chạy vượt quá ngưỡng thời gian cứng (_hardcoded threshold_), quá trình xử lý sẽ tự động bị ngắt.
    

### 3. SQL UDF (SQL Routine)

- **Các câu lệnh điều khiển hỗ trợ:** Ngoài các hàm built-in và toán tử thông thường, SQL UDF hỗ trợ các câu lệnh lập trình thủ tục: `BEGIN`, `CASE`, `DECLARE`, `IF`, `ITERATE` (bỏ qua phần còn lại của vòng lặp hiện tại, nhảy sang vòng tiếp theo), `LEAVE` (thoát khỏi khối lệnh), `LOOP`, `REPEAT`, `RETURN`, `SET`, `WHILE`.

```sql
WITH
  FUNCTION doubleup(x integer)
    RETURNS integer
    RETURN x * 2
SELECT doubleup(21);
-- 42
```

- **Nhãn điều hướng (Labels):** Có thể gắn nhãn (ví dụ `top: REPEAT ... END REPEAT;`) trước các từ khóa `CASE`, `IF`, `LOOP`, `REPEAT`, `WHILE` để lệnh `ITERATE` hoặc `LEAVE` nhảy thẳng ra/vào các khối lồng nhau (_nested blocks_) ở tầng ngoài chứ không chỉ khối trong cùng.

```sql
top: REPEAT
  SET a = a + 1;
  IF a <= 3 THEN
    ITERATE top;
  END IF;
  SET b = b + 1;
  UNTIL a >= 10
END REPEAT;
```

- **Giới hạn cứng của SQL UDF:**
    
    - Hàm phải được khai báo trước khi có lệnh gọi tới nó.
        
    - **Không hỗ trợ đệ quy** (_recursion_) hay đệ quy chéo (_mutual recursion_).
        
    - **Không được phép chạy câu lệnh truy vấn dữ liệu** (như `SELECT`) bên trong thân UDF. UDF chỉ nhận giá trị đầu vào qua tham số và trả kết quả qua `RETURN`.
        

### 4. Python UDF (Chạy trên WebAssembly Sandbox)

- **Cú pháp khai báo:** Thêm `LANGUAGE PYTHON`, chỉ định hàm Python sẽ được gọi thông qua `WITH (handler = 'ten_ham_python')`, và đặt mã nguồn Python trong cặp dấu `$$ ... $$` sau từ khóa `AS`.

```sql
WITH
  FUNCTION doubleup(x integer)
    RETURNS integer
    LANGUAGE PYTHON
    WITH (handler = 'twice')
    AS $$
    def twice(a):
        return a * 2
    $$
SELECT doubleup(21);
-- 42
```

- **Môi trường thực thi & Bảo mật:**
    
    - Trino chạy **Python 3.13.0** bên trong một môi trường cô lập **WebAssembly (WASM) sandbox** nằm trong JVM của Trino.
        
    - **Cách ly hoàn toàn:** Code Python không thể truy cập mạng (_network_), hệ thống tệp tin (_file system_), công cụ dòng lệnh hay cài đặt thêm thư viện ngoài. Các module hệ thống như `os`/`subprocess`, `sqlite3`, `ssl`, `multiprocessing`, `tkinter`, `webbrowser`... đều bị loại bỏ.
        
    - **Thư viện bên thứ 3 được tích hợp sẵn:** `attrs`, `bleach`, `charset-normalizer`, `defusedxml`, `idna`, `jmespath`, `jsonschema`, `pyasn1`, `pyparsing`, `python-dateutil`, `rsa`, `tomli`, `ua-parser`.
        
- **Ánh xạ kiểu dữ liệu (Type Mapping) giữa Trino và Python:**
    
    - **Cấu trúc phức hợp:** `ROW` $\leftrightarrow$ `tuple` | `ARRAY` $\leftrightarrow$ `list` | `MAP` $\leftrightarrow$ `dict`
        
    - **Số & Logic:** `TINYINT` / `SMALLINT` / `INTEGER` / `BIGINT` $\leftrightarrow$ `int` | `REAL` / `DOUBLE` $\leftrightarrow$ `float` | `DECIMAL` $\leftrightarrow$ `decimal.Decimal` | `BOOLEAN` $\leftrightarrow$ `bool`
        
    - **Chuỗi & Nhị phân:** `VARCHAR` / `JSON` $\leftrightarrow$ `str` | `VARBINARY` $\leftrightarrow$ `bytes`
        
    - **Thời gian:** `DATE` $\leftrightarrow$ `datetime.date` | `TIME` $\leftrightarrow$ `datetime.time` | `TIMESTAMP` $\leftrightarrow$ `datetime.datetime` _(Lưu ý: Python chỉ hỗ trợ độ chính xác tới microsecond nên giá trị có độ chính xác cao hơn sẽ bị làm tròn; với kiểu `WITH TIME ZONE`, Trino chỉ hỗ trợ múi giờ dạng độ lệch cố định / fixed offset)._
        
    - **Khoảng thời gian & Định danh:** `INTERVAL YEAR TO MONTH` $\leftrightarrow$ `int` (tổng số tháng) | `INTERVAL DAY TO SECOND` $\leftrightarrow$ `datetime.timedelta` | `UUID` $\leftrightarrow$ `uuid.UUID` | `IPADDRESS` $\leftrightarrow$ `ipaddress.IPv4Address` hoặc `IPv6Address`.