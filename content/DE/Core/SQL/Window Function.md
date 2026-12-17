### 1. Bản chất: Window Function vs. `GROUP BY`

Cả hai đều thực hiện tính toán trên một tập hợp các dòng dữ liệu, nhưng điểm khác biệt cốt lõi nằm ở **số lượng dòng trả về**:

- **`GROUP BY`:** Gộp nhiều dòng thành **1 dòng duy nhất** (làm mất chi tiết từng dòng gốc).
    
- **Window Function:** **Giữ nguyên toàn bộ số dòng gốc**, chỉ thêm một cột mới chứa kết quả tính toán cho từng dòng đó.
    
![[Pasted image 20261218003154.png]]

### 2. Cú pháp chuẩn (Syntax)

```sql
SELECT 
    ten_cot,
    TEN_HAM(cot_tinh_toan) OVER (
        [PARTITION BY cot_phan_nhom]
        [ORDER BY cot_sap_xep ASC|DESC]
        [ROWS|RANGE BETWEEN ... AND ...]
    ) AS ten_cot_moi
FROM ten_bang;
```

**Giải thích thành phần trong `OVER (...)`:**

- **`PARTITION BY` (Tùy chọn):** Chia dữ liệu thành các nhóm nhỏ (giống `GROUP BY` nhưng không gộp dòng). Bỏ trống nghĩa là tính trên toàn bộ bảng.
    
- **`ORDER BY` (Tùy chọn):** Sắp xếp thứ tự các dòng _trong từng nhóm_. Bắt buộc phải có đối với các hàm xếp hạng (`RANK`, `ROW_NUMBER`) và hàm so sánh dòng (`LAG`, `LEAD`).
    
- **Window Frame (`ROWS BETWEEN ...` - Tùy chọn):** Giới hạn phạm vi các dòng xung quanh dòng hiện tại để tính toán (thường dùng cho Running Total hoặc Moving Average).
    

### 3. 3 Nhóm Window Function phổ biến nhất

|**Nhóm hàm**|**Tên hàm**|**Công dụng chính**|
|---|---|---|
|**Xếp hạng** _(Ranking)_|`ROW_NUMBER()`|Đánh số thứ tự liên tục: `1, 2, 3, 4` (không trùng số).|
||`RANK()`|Đồng hạng sẽ cùng số, **nhảy cóc** số tiếp theo: `1, 2, 2, 4`.|
||`DENSE_RANK()`|Đồng hạng sẽ cùng số, **không nhảy cóc**: `1, 2, 2, 3`.|
||`NTILE(n)`|Chia tập dữ liệu thành `n` nhóm bằng nhau (tứ phân vị, bách phân vị).|
|**Giá trị / So sánh** _(Value / Analytic)_|`LAG(col, offset, default)`|Lấy giá trị của dòng **phía trước** (cách `offset` dòng).|
||`LEAD(col, offset, default)`|Lấy giá trị của dòng **phía sau**.|
||`FIRST_VALUE(col)` / `LAST_VALUE(col)`|Lấy giá trị đầu tiên / cuối cùng trong cửa sổ dữ liệu.|
|**Tổng hợp** _(Aggregate)_|`SUM()`, `AVG()`, `COUNT()`, `MIN()`, `MAX()`|Tính tổng, trung bình, đếm... nhưng vẫn giữ chi tiết từng dòng.|

### 4. Các mẫu code thực tế hay dùng (Code Snippets)

**A. Tìm Top N trong từng nhóm (ví dụ: Top 3 nhân viên lương cao nhất mỗi phòng ban):**


```sql
WITH ranked_emp AS (
    SELECT 
        name, department, salary,
        DENSE_RANK() OVER(PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT name, department, salary 
FROM ranked_emp 
WHERE rnk <= 3;
```

**B. Tính tăng trưởng so với kỳ trước (MoM / YoY):**


```sql
SELECT 
    month, 
    revenue,
    LAG(revenue, 1) OVER(ORDER BY month) AS prev_month_revenue,
    revenue - LAG(revenue, 1) OVER(ORDER BY month) AS diff
FROM monthly_sales;
```

**C. Tính tổng lũy kế (Running Total) & Trung bình trượt 3 ngày (Moving Average):**


```sql
SELECT 
    order_date, 
    daily_sales,
    -- Tổng lũy kế từ đầu đến ngày hiện tại
    SUM(daily_sales) OVER(ORDER BY order_date) AS running_total,
    -- Trung bình 3 ngày gần nhất (2 ngày trước + hôm nay)
    AVG(daily_sales) OVER(
        ORDER BY order_date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3d
FROM sales;
```

### 5. Lưu ý quan trọng khi đi phỏng vấn & làm việc

1. **Không dùng trực tiếp trong `WHERE`:** Do thứ tự thực thi SQL chạy `WHERE` **trước** `SELECT` (nơi chứa Window Function), nên muốn lọc kết quả của Window Function bắt buộc phải bọc nó trong **CTE (`WITH ... AS`)** hoặc **Subquery**.
    
2. **Thứ tự thực thi:** `FROM` → `WHERE` → `GROUP BY` → `HAVING` → **Window Function** (`SELECT`) → `DISTINCT` → `ORDER BY` → `LIMIT`.
    
3. **Bẫy của `LAST_VALUE()`:** Khi có `ORDER BY`, khung mặc định là `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (chỉ tính từ đầu đến dòng hiện tại). Vì vậy muốn `LAST_VALUE()` lấy đúng dòng cuối cùng của cả nhóm, cần thêm `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.