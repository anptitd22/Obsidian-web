Cả hai đều là mô hình **dimensional modeling** (theo Kimball), gồm:

- **Fact table**: chứa số đo (doanh thu, số lượng) và khóa ngoại trỏ tới các dimension.
- **Dimension table**: chứa thông tin mô tả (khách hàng, sản phẩm, thời gian).

**Star Schema**: fact ở giữa, các dimension nối **trực tiếp** vào fact. Dimension được **denormalized** (gộp phẳng).

```
dim_product(product_id, name, category_name, brand_name)
        |
dim_date — fact_sales — dim_customer
```

**Snowflake Schema**: dimension được **normalized**, tách thành nhiều bảng con.

```
dim_product(product_id, name, category_id) → dim_category(category_id, category_name)
                                            → dim_brand(...)
```

|Tiêu chí|Star Schema|Snowflake Schema|
|---|---|---|
|Chuẩn hóa dimension|Denormalized|Normalized (3NF)|
|Số lượng JOIN|Ít, query đơn giản|Nhiều, query phức tạp hơn|
|Hiệu năng truy vấn|Nhanh hơn|Chậm hơn do nhiều JOIN|
|Dung lượng lưu trữ|Tốn hơn (dữ liệu bị lặp)|Tiết kiệm hơn|
|Dư thừa dữ liệu|Có|Ít|
|Bảo trì, cập nhật|Khó hơn khi thuộc tính thay đổi (phải sửa nhiều dòng)|Dễ hơn, sửa ở một chỗ|
|Phù hợp|BI, dashboard, người dùng business|Dimension rất lớn, phân cấp sâu, cần tiết kiệm lưu trữ|

👉 **Câu chốt:** _"Trong thực tế, Star Schema phổ biến hơn, vì lưu trữ trên cloud ngày nay rẻ còn hiệu năng truy vấn và sự dễ hiểu cho người dùng BI quan trọng hơn. Snowflake Schema chỉ đáng dùng khi dimension có phân cấp sâu hoặc rất lớn."_

**Mẹo ghi điểm:** nhà tuyển dụng thường hỏi tiếp. Bạn nên chuẩn bị trước vài câu:

- **Snowflake Schema khác Snowflake (công ty)**: một bên là mô hình dữ liệu, một bên là nền tảng data warehouse. Đừng nhầm hai thứ này.
- **SCD (Slowly Changing Dimension)**: Type 1 ghi đè giá trị cũ, Type 2 thêm dòng mới kèm `valid_from`/`valid_to` để giữ lịch sử.
- **Grain của fact table**: mỗi dòng trong fact đại diện cho cái gì, ví dụ một dòng là một sản phẩm trong một đơn hàng.
- **Galaxy schema (fact constellation)**: nhiều fact table dùng chung các dimension.