> Làm trên bộ dữ liệu DSC Shop. Tự viết và chạy truy vấn trước, sau đó mới mở **Đáp án** để so kết quả. Quy ước "đơn đã thanh toán" và "doanh thu" ở [bài học](../../lessons/11-review-2.md#quy-ước-dùng-trong-bài).

## Bài tập

### Cơ bản

**Bài 1 ([Hàm tổng hợp](../../lessons/08-aggregate-functions.md)).** Trong một câu truy vấn, cho biết: cửa hàng có tất cả bao nhiêu đơn, bao nhiêu đơn có nhân viên phụ trách (cột `employee_id` khác `NULL`), và bao nhiêu khách khác nhau đã từng đặt đơn.

<details>
<summary>Đáp án</summary>

```sql
SELECT COUNT(*)                    AS tong_don,
       COUNT(employee_id)          AS don_co_nhan_vien,
       COUNT(DISTINCT customer_id) AS so_khach
FROM orders;
```

Kết quả:

| tong_don | don_co_nhan_vien | so_khach |
| --- | --- | --- |
| 40 | 15 | 16 |

- `COUNT(*)` đếm mọi dòng.
- `COUNT(employee_id)` bỏ qua dòng `NULL`: đơn online không có nhân viên.
- `COUNT(DISTINCT customer_id)` đếm mỗi khách một lần dù khách đặt nhiều đơn.
</details>

**Bài 2 ([Hàm tổng hợp](../../lessons/08-aggregate-functions.md)).** Giá sản phẩm rẻ nhất, đắt nhất, giá trung bình (làm tròn tới đồng) và số sản phẩm.

<details>
<summary>Đáp án</summary>

```sql
SELECT MIN(price)        AS re_nhat,
       MAX(price)        AS dat_nhat,
       ROUND(AVG(price)) AS gia_tb,
       COUNT(*)          AS so_sp
FROM products;
```

Kết quả:

| re_nhat | dat_nhat | gia_tb | so_sp |
| --- | --- | --- | --- |
| 150000 | 32990000 | 10832875 | 24 |
</details>

**Bài 3 ([GROUP BY và HAVING](../../lessons/09-group-by-having.md)).** Đếm số đơn theo từng trạng thái, trạng thái nhiều đơn xếp trước; số đơn bằng nhau thì xếp theo tên trạng thái.

<details>
<summary>Đáp án</summary>

```sql
SELECT status, COUNT(*) AS so_don
FROM orders
GROUP BY status
ORDER BY so_don DESC, status;
```

Kết quả:

| status | so_don |
| --- | --- |
| delivered | 33 |
| cancelled | 3 |
| paid | 2 |
| pending | 1 |
| shipped | 1 |
</details>

**Bài 4 ([JOIN](../../lessons/10-join.md)).** 5 đơn đặt gần nhất: mã đơn, ngày đặt, **tên khách** và kênh bán.

<details>
<summary>Đáp án</summary>

```sql
SELECT o.order_id, o.order_date, c.full_name, o.channel
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
ORDER BY o.order_date DESC, o.order_id DESC
LIMIT 5;
```

Kết quả:

| order_id | order_date | full_name | channel |
| --- | --- | --- | --- |
| 40 | 2026-10-14 22:00:00+07 | Lê Hoàng Cường | online |
| 39 | 2026-10-05 09:00:00+07 | Nguyễn Văn An | online |
| 38 | 2026-09-20 16:30:00+07 | Phan Thị Oanh | online |
| 37 | 2026-09-02 10:00:00+07 | Nguyễn Văn An | online |
| 36 | 2026-08-08 18:00:00+07 | Mai Đức Uy | offline |

Thêm `o.order_id DESC` sau ngày để thứ tự luôn xác định, kể cả khi hai đơn cùng giờ.
</details>

### Vận dụng

**Bài 5 ([GROUP BY và HAVING](../../lessons/09-group-by-having.md), [JOIN](../../lessons/10-join.md)).** Báo cáo năm 2025 theo từng tháng: số đơn đã thanh toán và doanh thu (làm tròn tới đồng), sắp theo tháng.

> Gợi ý: doanh thu nằm ở `order_items`, trạng thái và ngày nằm ở `orders`. Sau khi JOIN, mỗi đơn xuất hiện nhiều dòng (một dòng mỗi sản phẩm), nên đếm đơn phải dùng `COUNT(DISTINCT ...)`.

<details>
<summary>Đáp án</summary>

```sql
SELECT EXTRACT(MONTH FROM o.order_date) AS thang,
       COUNT(DISTINCT o.order_id) AS so_don,
       ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount))) AS doanh_thu
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status NOT IN ('pending', 'cancelled')
  AND o.order_date >= '2025-01-01' AND o.order_date < '2026-01-01'
GROUP BY EXTRACT(MONTH FROM o.order_date)
ORDER BY thang;
```

Kết quả:

| thang | so_don | doanh_thu |
| --- | --- | --- |
| 1 | 2 | 27689000 |
| 2 | 2 | 13661000 |
| 3 | 1 | 1380000 |
| 4 | 2 | 42379500 |
| 5 | 2 | 16570000 |
| 6 | 2 | 50769000 |
| 7 | 2 | 11720000 |
| 8 | 1 | 8980000 |
| 9 | 3 | 43568500 |
| 10 | 1 | 18990000 |
| 11 | 3 | 40762500 |
| 12 | 2 | 49661000 |

- Lọc năm bằng khoảng `>= '2025-01-01' AND < '2026-01-01'`, không bỏ sót đơn đặt tối 31/12.
- Viết `COUNT(*)` thay cho `COUNT(DISTINCT o.order_id)` sẽ ra số dòng hàng, không phải số đơn.
</details>

**Bài 6 ([GROUP BY và HAVING](../../lessons/09-group-by-having.md), [JOIN](../../lessons/10-join.md)).** Khách "thân thiết": có từ 3 đơn **không bị hủy** trở lên. Hiện mã khách, tên và số đơn, nhiều đơn xếp trước, bằng nhau thì theo mã khách.

<details>
<summary>Đáp án</summary>

```sql
SELECT c.customer_id, c.full_name, COUNT(*) AS so_don
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status <> 'cancelled'
GROUP BY c.customer_id, c.full_name
HAVING COUNT(*) >= 3
ORDER BY so_don DESC, c.customer_id;
```

Kết quả:

| customer_id | full_name | so_don |
| --- | --- | --- |
| 1 | Nguyễn Văn An | 5 |
| 2 | Trần Thị Bình | 4 |
| 3 | Lê Hoàng Cường | 3 |
| 6 | Võ Quốc Phong | 3 |

- `WHERE` bỏ đơn hủy **trước** khi nhóm; `HAVING` lọc các nhóm **sau** khi đếm.
- Phải nhóm theo `customer_id`. Nhóm theo `full_name` sẽ gộp khách 1 và khách 15 (cùng tên "Nguyễn Văn An") thành một dòng 7 đơn.
</details>

**Bài 7 ([JOIN](../../lessons/10-join.md)).** Mỗi danh mục có bao nhiêu sản phẩm? Hiện **mọi** danh mục, kể cả danh mục không có sản phẩm nào (số 0). Nhiều sản phẩm xếp trước, bằng nhau thì theo mã danh mục.

<details>
<summary>Đáp án</summary>

```sql
SELECT c.category_id, c.name, COUNT(p.product_id) AS so_san_pham
FROM categories c
LEFT JOIN products p ON p.category_id = c.category_id
GROUP BY c.category_id, c.name
ORDER BY so_san_pham DESC, c.category_id;
```

Kết quả:

| category_id | name | so_san_pham |
| --- | --- | --- |
| 7 | Điện thoại | 4 |
| 10 | Chuột & Bàn phím | 4 |
| 3 | Laptop gaming | 3 |
| 4 | Laptop văn phòng | 3 |
| 5 | PC & Màn hình | 3 |
| 11 | Tai nghe & Loa | 3 |
| 8 | Máy tính bảng | 2 |
| 12 | Sạc & Cáp | 2 |
| 1 | Máy tính | 0 |
| 2 | Laptop | 0 |
| 6 | Điện thoại & Tablet | 0 |
| 9 | Phụ kiện | 0 |
| 13 | Thiết bị mạng | 0 |

- `LEFT JOIN` giữ danh mục không ghép được sản phẩm nào. Danh mục 1, 2, 6, 9 là danh mục cha (sản phẩm nằm ở danh mục con), danh mục 13 chưa có hàng.
- Dùng `COUNT(*)` thì các danh mục đó ra **1** thay vì 0, vì sau `LEFT JOIN` mỗi danh mục vẫn có một dòng (cột của `products` là `NULL`). `COUNT(p.product_id)` bỏ qua `NULL` nên ra 0.
</details>

**Bài 8 ([JOIN](../../lessons/10-join.md)).** Sản phẩm nào chưa từng được bán (không có trong bất kỳ đơn nào)? Hiện mã, `sku` và tên.

<details>
<summary>Đáp án</summary>

```sql
SELECT p.product_id, p.sku, p.name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.product_id IS NULL
ORDER BY p.product_id;
```

Kết quả:

| product_id | sku | name |
| --- | --- | --- |
| 24 | ACC-009 | Lót chuột DSC XXL |

Đây là anti-join: giữ mọi sản phẩm bằng `LEFT JOIN`, rồi lấy những dòng không ghép được (cột bên phải là `NULL`). Kiểm `IS NULL` trên cột không bao giờ `NULL` khi ghép được, ở đây là `oi.product_id`.
</details>

### Thử thách

**Bài 9 ([JOIN](../../lessons/10-join.md)).** Danh sách nhân viên kèm tên quản lý trực tiếp. Người không có quản lý (giám đốc) vẫn phải hiện, cột quản lý để trống.

<details>
<summary>Đáp án</summary>

```sql
SELECT e.employee_id, e.full_name, e.title, m.full_name AS quan_ly
FROM employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
ORDER BY e.employee_id;
```

Kết quả:

| employee_id | full_name | title | quan_ly |
| --- | --- | --- | --- |
| 1 | Nguyễn Thành Long | Giám đốc | NULL |
| 2 | Lê Thị Hạnh | Trưởng phòng Kinh doanh | Nguyễn Thành Long |
| 3 | Trần Quốc Bảo | Trưởng phòng Kỹ thuật | Nguyễn Thành Long |
| 4 | Phạm Thị Thu | Nhân viên bán hàng | Lê Thị Hạnh |
| 5 | Đỗ Minh Tuấn | Nhân viên bán hàng | Lê Thị Hạnh |
| 6 | Vũ Hoài Nam | Nhân viên bán hàng | Lê Thị Hạnh |
| 7 | Lâm Gia Huy | Kỹ thuật viên | Trần Quốc Bảo |
| 8 | Kiều Anh Thư | Thực tập sinh bán hàng | Phạm Thị Thu |

SELF JOIN: cùng bảng `employees` đóng hai vai, `e` là nhân viên, `m` là quản lý. Dùng `JOIN` thường thì giám đốc biến mất vì `manager_id` là `NULL`.
</details>

**Bài 10. Tìm lỗi ([JOIN](../../lessons/10-join.md), mục 9).** Đề: "Mỗi khách có bao nhiêu đơn **đã giao** (`delivered`)? Hiện mọi khách, kể cả khách chưa có đơn đã giao nào (số 0)". Một bạn viết:

```sql
SELECT c.customer_id, c.full_name, COUNT(*) AS so_don_da_giao
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'delivered'
GROUP BY c.customer_id, c.full_name
ORDER BY c.customer_id;
```

Truy vấn trả về 16 dòng. Bảng `customers` có 18 khách. Khách nào bị mất, vì sao? Câu này có mấy lỗi? Sửa lại.

<details>
<summary>Đáp án</summary>

Mất khách 16 (Tạ Quang Sơn) và 17 (Châu Ngọc Trâm), hai khách chưa đặt đơn nào. Có **hai** lỗi:

1. **Điều kiện ở `WHERE`.** Sau `LEFT JOIN`, khách không có đơn có `o.status` là `NULL`. `WHERE o.status = 'delivered'` loại mọi dòng `NULL`, nên `LEFT JOIN` thành `INNER JOIN`. Sửa: đưa điều kiện vào `ON`, để nó chỉ quyết định đơn nào được ghép, không loại khách.
2. **`COUNT(*)`.** Chỉ sửa lỗi 1 thì khách 16 và 17 hiện lại nhưng với số **1**: mỗi khách vẫn có một dòng (các cột của `orders` là `NULL`), và `COUNT(*)` đếm dòng đó. Sửa: `COUNT(o.order_id)`.

```sql
SELECT c.customer_id, c.full_name, COUNT(o.order_id) AS so_don_da_giao
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.status = 'delivered'
GROUP BY c.customer_id, c.full_name
ORDER BY c.customer_id;
```

Kết quả:

| customer_id | full_name | so_don_da_giao |
| --- | --- | --- |
| 1 | Nguyễn Văn An | 4 |
| 2 | Trần Thị Bình | 4 |
| 3 | Lê Hoàng Cường | 2 |
| 4 | Phạm Minh Duy | 2 |
| 5 | Hoàng Thị Em | 1 |
| 6 | Võ Quốc Phong | 3 |
| 7 | Đặng Thu Giang | 2 |
| 8 | Bùi Văn Hùng | 2 |
| 9 | Ngô Thị Lan | 2 |
| 10 | Dương Minh Khoa | 2 |
| 11 | Lý Thanh Mai | 2 |
| 12 | Trịnh Công Nam | 1 |
| 13 | Phan Thị Oanh | 1 |
| 14 | Huỳnh Tấn Phát | 2 |
| 15 | Nguyễn Văn An | 1 |
| 16 | Tạ Quang Sơn | 0 |
| 17 | Châu Ngọc Trâm | 0 |
| 18 | Mai Đức Uy | 2 |
</details>

**Bài 11 ([GROUP BY và HAVING](../../lessons/09-group-by-having.md), [JOIN](../../lessons/10-join.md)).** Doanh số của nhân viên bán hàng (chức danh có chữ "bán hàng", không phân biệt hoa thường): mã, tên, số đơn đã thanh toán đã bán và doanh thu (làm tròn tới đồng). Nhân viên chưa bán được đơn nào vẫn phải hiện với số 0. Doanh thu cao xếp trước.

> Gợi ý: đi từ `employees`, `LEFT JOIN` sang `orders` rồi `order_items`. Điều kiện "đơn đã thanh toán" thuộc bảng `orders`, nên đặt ở đâu (Bài 10)? Không có đơn thì `SUM` ra `NULL`: dùng `COALESCE`.

<details>
<summary>Đáp án</summary>

```sql
SELECT e.employee_id, e.full_name,
       COUNT(DISTINCT o.order_id) AS so_don,
       COALESCE(ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount))), 0) AS doanh_thu
FROM employees e
LEFT JOIN orders o       ON o.employee_id = e.employee_id
                        AND o.status NOT IN ('pending', 'cancelled')
LEFT JOIN order_items oi ON oi.order_id = o.order_id
WHERE e.title ILIKE '%bán hàng%'
GROUP BY e.employee_id, e.full_name
ORDER BY doanh_thu DESC, e.employee_id;
```

Kết quả:

| employee_id | full_name | so_don | doanh_thu |
| --- | --- | --- | --- |
| 6 | Vũ Hoài Nam | 4 | 82907500 |
| 4 | Phạm Thị Thu | 5 | 63700000 |
| 5 | Đỗ Minh Tuấn | 5 | 63401000 |
| 8 | Kiều Anh Thư | 1 | 1640000 |

- Điều kiện `e.title ILIKE ...` thuộc bảng **trái** nên đặt ở `WHERE` là đúng; điều kiện trạng thái đơn thuộc bảng **phải** nên đặt trong `ON`.
- `ILIKE` khớp cả "Nhân viên bán hàng" lẫn "Thực tập sinh bán hàng", nhưng không khớp "Trưởng phòng Kinh doanh".
- Hiện mọi nhân viên bán hàng đều đã bán ít nhất một đơn. Câu vẫn viết bằng `LEFT JOIN` và `COALESCE` để khi có nhân viên mới chưa bán gì, báo cáo vẫn hiện họ với số 0.
</details>

## Tự đánh giá

Có 11 bài. Tự chấm mỗi bài 1 điểm nếu kết quả của bạn khớp từng con số, không cần giống từng chữ trong câu lệnh.

- **Từ 8 điểm:** xong track SQL cơ bản, sẵn sàng sang [SQL trung cấp](/tracks/sql-intermediate).
- **5 đến 7 điểm:** đọc lại các bài học ghi trong ngoặc của bài làm sai, làm lại rồi chấm lần nữa.
- **Dưới 5 điểm:** làm lại phần bài tập của [GROUP BY và HAVING](../../lessons/09-group-by-having.md) và [JOIN](../../lessons/10-join.md) trước khi quay lại bài này.

Nếu chỉ mang theo một thói quen: **sau mỗi `LEFT JOIN`, kiểm tra xem các dòng "không ghép được" có còn đó không**. Đếm số dòng trước và sau khi JOIN là cách nhanh nhất để thấy lỗi ở Bài 7, 10 và 11.
