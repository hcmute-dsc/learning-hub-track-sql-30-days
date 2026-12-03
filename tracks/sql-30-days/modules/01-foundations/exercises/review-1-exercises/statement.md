> Làm trên bộ dữ liệu DSC Shop. Tự viết và chạy truy vấn trước, sau đó mới mở **Đáp án** để so kết quả.

## Bài tập

### Cơ bản

**Bài 1 ([Giới thiệu SQL, RDBMS và môi trường thực hành](../../lessons/01-intro-to-sql-and-dbms.md), [Bảng, kiểu dữ liệu và ràng buộc](../../lessons/02-table-structure-and-data-types.md)).** Không đọc file schema, dùng lệnh psql để xem cấu trúc bảng `order_items`. Trả lời: khóa chính gồm những cột nào? Cột `discount` có kiểu gì, mặc định bao nhiêu, bị ràng buộc gì? Xóa một đơn hàng thì các dòng của nó trong `order_items` ra sao?

<details>
<summary>Đáp án</summary>

```text
\d order_items
```

Kết quả:

```text
                  Table "shop.order_items"
   Column   |     Type      | Collation | Nullable | Default
------------+---------------+-----------+----------+---------
 order_id   | integer       |           | not null |
 product_id | integer       |           | not null |
 quantity   | integer       |           | not null |
 unit_price | numeric(12,0) |           | not null |
 discount   | numeric(3,2)  |           | not null | 0
Indexes:
    "order_items_pkey" PRIMARY KEY, btree (order_id, product_id)
    "order_items_product_id_idx" btree (product_id)
Check constraints:
    "order_items_discount_check" CHECK (discount >= 0::numeric AND discount <= 1::numeric)
    "order_items_quantity_check" CHECK (quantity > 0)
    "order_items_unit_price_check" CHECK (unit_price >= 0::numeric)
Foreign-key constraints:
    "order_items_order_id_fkey" FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
    "order_items_product_id_fkey" FOREIGN KEY (product_id) REFERENCES products(product_id)
```

- Khóa chính ghép từ hai cột `(order_id, product_id)`: một sản phẩm chỉ xuất hiện một lần trong mỗi đơn.
- `discount` là `numeric(3,2)` (tối đa 9.99, hai chữ số thập phân), mặc định `0`, `CHECK` trong khoảng 0 đến 1.
- `ON DELETE CASCADE`: xóa đơn thì các dòng hàng của đơn bị xóa theo.
</details>

**Bài 2 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md), [ORDER BY và LIMIT, sắp xếp và phân trang](../../lessons/04-order-by-limit.md)).** Liệt kê `sku`, `name`, `price` của các sản phẩm có giá từ 5 triệu đến 10 triệu (tính cả hai đầu), giá cao xếp trước.

<details>
<summary>Đáp án</summary>

```sql
SELECT sku, name, price
FROM products
WHERE price BETWEEN 5000000 AND 10000000
ORDER BY price DESC;
```

Kết quả:

| sku | name | price |
| --- | --- | --- |
| PC-003 | PC văn phòng DSC Basic | 9990000 |
| TAB-002 | Samsung Galaxy Tab S9 FE | 9490000 |
| ACC-004 | Tai nghe Sony WH-1000XM5 | 7990000 |
| PC-001 | Màn hình LG UltraGear 27 inch | 6490000 |
| ACC-005 | Tai nghe AirPods Pro 2 | 5990000 |
</details>

**Bài 3 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md)).** Bộ phận chăm sóc khách chỉ gọi những khách thiếu **ít nhất hai** trong ba thông tin `email`, `phone`, `birth_date`. Liệt kê `customer_id`, `full_name`, `email`, `phone`, `birth_date`, sắp theo `customer_id`.

> Gợi ý: "ít nhất hai trong ba" nghĩa là một trong ba cặp (email, phone), (email, birth_date), (phone, birth_date) cùng NULL.

<details>
<summary>Đáp án</summary>

```sql
SELECT customer_id, full_name, email, phone, birth_date
FROM customers
WHERE (email IS NULL AND phone IS NULL)
   OR (email IS NULL AND birth_date IS NULL)
   OR (phone IS NULL AND birth_date IS NULL)
ORDER BY customer_id;
```

Kết quả:

| customer_id | full_name | email | phone | birth_date |
| --- | --- | --- | --- | --- |
| 5 | Hoàng Thị Em | NULL | 0934567890 | NULL |
| 13 | Phan Thị Oanh | oanh.phan@hotmail.com | NULL | NULL |
| 17 | Châu Ngọc Trâm | NULL | NULL | NULL |

Khách 3 và 7 chỉ thiếu số điện thoại nên không có mặt. Ngoặc quanh từng cặp `AND` là bắt buộc để đọc đúng ý, dù `AND` vốn được tính trước `OR`.
</details>

**Bài 4 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md), [ORDER BY và LIMIT, sắp xếp và phân trang](../../lessons/04-order-by-limit.md)).** 5 sản phẩm đắt nhất đang kinh doanh (`is_active = TRUE`).

<details>
<summary>Đáp án</summary>

```sql
SELECT sku, name, price
FROM products
WHERE is_active = TRUE
ORDER BY price DESC
LIMIT 5;
```

Kết quả:

| sku | name | price |
| --- | --- | --- |
| LAP-001 | ASUS ROG Strix G16 | 32990000 |
| LAP-002 | Lenovo Legion 5 | 29990000 |
| LAP-005 | MacBook Air M2 13 inch | 24990000 |
| LAP-003 | Acer Nitro V 15 | 21990000 |
| PHN-001 | iPhone 15 128GB | 19990000 |
</details>

**Bài 5 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md)).** Bộ phận marketing muốn gửi ưu đãi riêng cho khách **không** dùng Gmail và cũng **không** dùng email sinh viên HCMUTE (`@student.hcmute.edu.vn`), tính cả khách chưa có email (để nhắc họ bổ sung). Liệt kê `customer_id`, `full_name`, `email`, sắp theo `customer_id`.

> Gợi ý: `NOT LIKE` gặp `email` NULL thì cho `UNKNOWN`.

<details>
<summary>Đáp án</summary>

```sql
SELECT customer_id, full_name, email
FROM customers
WHERE email IS NULL
   OR (email NOT LIKE '%@gmail.com' AND email NOT LIKE '%@student.hcmute.edu.vn')
ORDER BY customer_id;
```

Kết quả:

| customer_id | full_name | email |
| --- | --- | --- |
| 3 | Lê Hoàng Cường | cuong.le@outlook.com |
| 5 | Hoàng Thị Em | NULL |
| 8 | Bùi Văn Hùng | hung.bui@yahoo.com |
| 13 | Phan Thị Oanh | oanh.phan@hotmail.com |
| 17 | Châu Ngọc Trâm | NULL |

Thiếu vế `email IS NULL` thì chỉ còn 3 dòng (3, 8, 13): khách 5 và 17 biến mất vì `NULL NOT LIKE ...` là `UNKNOWN`.
</details>

**Bài 6 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md), [ORDER BY và LIMIT, sắp xếp và phân trang](../../lessons/04-order-by-limit.md)).** Tìm sản phẩm của Logitech hoặc Samsung dựa vào tên, không phân biệt hoa thường (người dùng có thể gõ `logitech`). Sắp theo giá tăng dần.

<details>
<summary>Đáp án</summary>

```sql
SELECT sku, name, price
FROM products
WHERE name ILIKE '%logitech%'
   OR name ILIKE '%samsung%'
ORDER BY price;
```

Kết quả:

| sku | name | price |
| --- | --- | --- |
| ACC-001 | Chuột Logitech G102 | 399000 |
| ACC-002 | Chuột Logitech MX Master 3S | 2490000 |
| TAB-002 | Samsung Galaxy Tab S9 FE | 9490000 |
| PHN-002 | Samsung Galaxy S24 | 18990000 |

`ILIKE` là của PostgreSQL. Ở hệ khác, viết `LOWER(name) LIKE '%logitech%'`.
</details>

### Vận dụng

**Bài 7 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md), logic ba trị).** Viết truy vấn "khách không ở Hà Nội" bằng `WHERE city <> 'Hà Nội'`. So với số khách thực tế (18 khách, 4 người ở Hà Nội), kết quả thiếu ai? Sửa lại để lấy cả những người đó.

<details>
<summary>Đáp án</summary>

```sql
SELECT customer_id, full_name, city
FROM customers
WHERE city <> 'Hà Nội'
ORDER BY customer_id;
```

Kết quả: 12 dòng, trong khi `18 - 4 = 14`. Thiếu khách 11 và 17 vì `city` của họ là NULL: `NULL <> 'Hà Nội'` cho ra `UNKNOWN`, không phải `TRUE`, nên `WHERE` loại dòng đó.

```sql
SELECT customer_id, full_name, city
FROM customers
WHERE city <> 'Hà Nội' OR city IS NULL
ORDER BY customer_id;
```

| customer_id | full_name | city |
| --- | --- | --- |
| 1 | Nguyễn Văn An | TP. Hồ Chí Minh |
| 3 | Lê Hoàng Cường | Đà Nẵng |
| 4 | Phạm Minh Duy | TP. Hồ Chí Minh |
| 5 | Hoàng Thị Em | Cần Thơ |
| 6 | Võ Quốc Phong | Hồ Chí Minh |
| 8 | Bùi Văn Hùng | đà nẵng |
| 9 | Ngô Thị Lan | Hải Phòng |
| 10 | Dương Minh Khoa | TP. Hồ Chí Minh |
| 11 | Lý Thanh Mai | NULL |
| 12 | Trịnh Công Nam | Biên Hòa |
| 14 | Huỳnh Tấn Phát | TP.HCM |
| 16 | Tạ Quang Sơn | Cần Thơ |
| 17 | Châu Ngọc Trâm | NULL |
| 18 | Mai Đức Uy | Đà Nẵng |

(14 dòng.) Câu hỏi nghiệp vụ quyết định có lấy khách NULL hay không; điều quan trọng là bạn chọn có chủ đích.
</details>

**Bài 8 ([SELECT và WHERE, truy vấn và lọc dữ liệu](../../lessons/03-select-where.md), thứ tự ưu tiên).** Tìm các đơn đang xử lý (trạng thái `paid` hoặc `shipped`) giao tới `TP. Hồ Chí Minh`. Viết thử không có ngoặc và có ngoặc, giải thích vì sao kết quả khác nhau.

<details>
<summary>Đáp án</summary>

Sai (không ngoặc):

```sql
SELECT order_id, status, shipping_city
FROM orders
WHERE status = 'paid' OR status = 'shipped' AND shipping_city = 'TP. Hồ Chí Minh'
ORDER BY order_id;
```

| order_id | status | shipping_city |
| --- | --- | --- |
| 37 | shipped | TP. Hồ Chí Minh |
| 38 | paid | Hà Nội |
| 39 | paid | Hà Nội |

`AND` ưu tiên hơn `OR`, nên câu trên được hiểu là `status = 'paid' OR (status = 'shipped' AND shipping_city = '...')`: mọi đơn `paid` đều lọt vào, kể cả đơn giao Hà Nội.

Đúng:

```sql
SELECT order_id, status, shipping_city
FROM orders
WHERE (status = 'paid' OR status = 'shipped')
  AND shipping_city = 'TP. Hồ Chí Minh'
ORDER BY order_id;
```

| order_id | status | shipping_city |
| --- | --- | --- |
| 37 | shipped | TP. Hồ Chí Minh |

Gọn hơn: `WHERE status IN ('paid', 'shipped') AND shipping_city = 'TP. Hồ Chí Minh'`.
</details>

**Bài 9 ([ORDER BY và LIMIT, sắp xếp và phân trang](../../lessons/04-order-by-limit.md), [Toán tử, biểu thức và hàm thường dùng](../../lessons/05-operators-expressions.md)).** Với mỗi sản phẩm, tính tiền lãi `price - cost_price` và tỷ lệ lãi trên giá bán (%, làm tròn 1 chữ số). Lấy 5 sản phẩm có tỷ lệ lãi cao nhất; sản phẩm chưa có giá nhập phải nằm cuối, không được chiếm chỗ đầu bảng.

<details>
<summary>Đáp án</summary>

```sql
SELECT sku, name, price, cost_price,
       price - cost_price                            AS lai,
       ROUND((price - cost_price) * 100.0 / price, 1) AS ti_le_lai
FROM products
ORDER BY ti_le_lai DESC NULLS LAST
LIMIT 5;
```

Kết quả:

| sku | name | price | cost_price | lai | ti_le_lai |
| --- | --- | --- | --- | --- | --- |
| ACC-008 | Cáp USB-C to USB-C 1m | 150000 | 60000 | 90000 | 60.0 |
| ACC-001 | Chuột Logitech G102 | 399000 | 250000 | 149000 | 37.3 |
| ACC-007 | Sạc Anker 65W | 890000 | 600000 | 290000 | 32.6 |
| PHN-004 | Nokia 105 4G | 690000 | 500000 | 190000 | 27.5 |
| ACC-003 | Bàn phím cơ Keychron K2 | 1890000 | 1500000 | 390000 | 20.6 |

Hai điểm cần chú ý: với `DESC`, PostgreSQL mặc định đặt NULL lên đầu, nên phải ghi `NULLS LAST`. `price` và `cost_price` là `NUMERIC` nên phép chia đã ra số thập phân; viết `100.0` chỉ là thói quen an toàn, cần thiết khi cả hai vế là số nguyên (như `stock_quantity`). `ORDER BY` dùng được alias `ti_le_lai` vì nó chạy sau `SELECT`.
</details>

**Bài 10 ([ORDER BY và LIMIT, sắp xếp và phân trang](../../lessons/04-order-by-limit.md), [Toán tử, biểu thức và hàm thường dùng](../../lessons/05-operators-expressions.md)).** Cửa hàng chuẩn bị quà sinh nhật quý 4: liệt kê khách có sinh nhật từ tháng 10 đến tháng 12, gồm `full_name`, ngày sinh nhật dạng `DD/MM` (`sinh_nhat`) và số tuổi tròn trong năm 2026 (`tuoi_tron_2026`). Sắp theo thứ tự sinh nhật trong năm (tháng rồi ngày), không theo năm sinh.

> Gợi ý: `EXTRACT(MONTH FROM ...)` và `EXTRACT(DAY FROM ...)` dùng được cả trong `WHERE` lẫn `ORDER BY`.

<details>
<summary>Đáp án</summary>

```sql
SELECT full_name,
       TO_CHAR(birth_date, 'DD/MM')          AS sinh_nhat,
       2026 - EXTRACT(YEAR FROM birth_date) AS tuoi_tron_2026
FROM customers
WHERE EXTRACT(MONTH FROM birth_date) BETWEEN 10 AND 12
ORDER BY EXTRACT(MONTH FROM birth_date), EXTRACT(DAY FROM birth_date);
```

Kết quả:

| full_name | sinh_nhat | tuoi_tron_2026 |
| --- | --- | --- |
| Trịnh Công Nam | 10/10 | 36 |
| Lê Hoàng Cường | 02/11 | 27 |
| Tạ Quang Sơn | 12/12 | 24 |
| Ngô Thị Lan | 25/12 | 31 |

Sắp theo `birth_date` sẽ ra thứ tự năm sinh (Nam 1990 trước Lan 1995), không phải thứ tự sinh nhật. Sắp theo chuỗi `sinh_nhat` cũng sai (`02/11` đứng trước `10/10`). Khách chưa có ngày sinh tự bị loại vì `EXTRACT(MONTH FROM NULL)` là NULL. `BETWEEN` an toàn ở đây vì so trên số tháng, không phải cột ngày giờ.
</details>

**Bài 11 ([ORDER BY và LIMIT, sắp xếp và phân trang](../../lessons/04-order-by-limit.md)).** Trang sản phẩm hiển thị 5 sản phẩm mỗi trang, sắp giá giảm dần. Viết truy vấn lấy trang 2. Vì sao cần thêm `product_id` vào `ORDER BY`?

<details>
<summary>Đáp án</summary>

```sql
SELECT product_id, sku, name, price
FROM products
ORDER BY price DESC, product_id
LIMIT 5 OFFSET 5;
```

Kết quả:

| product_id | sku | name | price |
| --- | --- | --- | --- |
| 11 | PHN-002 | Samsung Galaxy S24 | 18990000 |
| 4 | LAP-004 | Dell Inspiron 14 | 18490000 |
| 6 | LAP-006 | HP Pavilion 15 | 16990000 |
| 14 | TAB-001 | iPad Air M2 11 inch | 16990000 |
| 9 | PC-003 | PC văn phòng DSC Basic | 9990000 |

`HP Pavilion 15` và `iPad Air M2 11 inch` cùng giá 16.990.000. Nếu chỉ `ORDER BY price DESC`, thứ tự giữa chúng không được đảm bảo, và khi chúng nằm ở ranh giới trang, một sản phẩm có thể hiện ở cả hai trang hoặc biến mất. Thêm cột khóa chính làm thứ tự xác định duy nhất. Trang `n` dùng `OFFSET (n - 1) * 5`.
</details>

**Bài 12 ([Toán tử, biểu thức và hàm thường dùng](../../lessons/05-operators-expressions.md)).** Tạo danh bạ khách ở `Hà Nội` dạng một cột `Tên - Số điện thoại`; ai chưa có số thì ghi `chưa có SĐT`. Sắp theo tên.

<details>
<summary>Đáp án</summary>

```sql
SELECT customer_id,
       full_name || ' - ' || COALESCE(phone, 'chưa có SĐT') AS danh_ba
FROM customers
WHERE city = 'Hà Nội'
ORDER BY full_name;
```

Kết quả:

| customer_id | danh_ba |
| --- | --- |
| 7 | Đặng Thu Giang - chưa có SĐT |
| 15 | Nguyễn Văn An - 0966777888 |
| 13 | Phan Thị Oanh - chưa có SĐT |
| 2 | Trần Thị Bình - 0912345678 |

Không có `COALESCE`, `full_name || ' - ' || NULL` cho ra NULL cả chuỗi: khách 7 và 13 sẽ có danh bạ trống. (`CONCAT` thì bỏ qua NULL, nhưng khi đó dòng kết thúc bằng `' - '` lơ lửng.)
</details>

**Bài 13 ([Toán tử, biểu thức và hàm thường dùng](../../lessons/05-operators-expressions.md)).** Liệt kê 5 dòng hàng có giảm giá mang lại thành tiền lớn nhất: `order_id`, `product_id`, `quantity`, `unit_price`, mức giảm dạng chữ như `5%`, và thành tiền `quantity * unit_price * (1 - discount)` làm tròn đến đồng.

> Gợi ý: ép `discount * 100` sang `INT` trước khi nối `'%'`; `ROUND(x)` làm tròn đến đồng.

<details>
<summary>Đáp án</summary>

```sql
SELECT order_id, product_id, quantity, unit_price,
       (discount * 100)::INT || '%'                    AS giam,
       ROUND(quantity * unit_price * (1 - discount)) AS thanh_tien
FROM order_items
WHERE discount > 0
ORDER BY thanh_tien DESC
LIMIT 5;
```

Kết quả:

| order_id | product_id | quantity | unit_price | giam | thanh_tien |
| --- | --- | --- | --- | --- | --- |
| 27 | 1 | 1 | 32990000 | 5% | 31340500 |
| 18 | 5 | 1 | 24990000 | 5% | 23740500 |
| 7 | 3 | 1 | 22990000 | 5% | 21840500 |
| 24 | 10 | 1 | 19990000 | 5% | 18990500 |
| 35 | 11 | 1 | 18990000 | 10% | 17091000 |

`discount * 100` là `5.00`; ép `::INT` để thành `5` trước khi nối chuỗi.
</details>

**Bài 14 ([Toán tử, biểu thức và hàm thường dùng](../../lessons/05-operators-expressions.md)).** Liệt kê các đơn đặt trong tháng 11/2025: `order_id`, ngày đặt (chỉ phần ngày), giờ đặt (chỉ phần giờ) và ghi chú. Lọc bằng điều kiện khoảng trên `order_date`.

<details>
<summary>Đáp án</summary>

```sql
SELECT order_id,
       order_date::DATE AS ngay,
       order_date::TIME AS gio,
       note
FROM orders
WHERE order_date >= '2025-11-01'
  AND order_date <  '2025-12-01'
ORDER BY order_date;
```

Kết quả:

| order_id | ngay | gio | note |
| --- | --- | --- | --- |
| 21 | 2025-11-11 | 19:00:00 | NULL |
| 22 | 2025-11-11 | 23:30:00 | Săn sale 11/11 |
| 23 | 2025-11-25 | 14:45:00 | NULL |

Điều kiện khoảng `>= ngày đầu tháng AND < ngày đầu tháng sau` không bỏ sót đơn đặt lúc 23:30 ngày cuối tháng, khác với `BETWEEN '2025-11-01' AND '2025-11-30'` (chỉ tới 00:00 ngày 30). Giờ hiển thị theo múi giờ của phiên làm việc; môi trường Docker của khóa học đặt sẵn `Asia/Ho_Chi_Minh`.
</details>

### Thử thách

**Bài 15 ([Bảng, kiểu dữ liệu và ràng buộc](../../lessons/02-table-structure-and-data-types.md), [Thêm, sửa, xóa dữ liệu (INSERT, UPDATE, DELETE)](../../lessons/06-insert-update-delete.md)).** Cửa hàng muốn thử tính năng mã giảm giá. Trên một bảng nháp `review_vouchers`:

1. Tạo bảng với các cột: `voucher_id` (khóa chính tự sinh), `code` (tối đa 20 ký tự, bắt buộc, không trùng), `discount_percent` (số nguyên, bắt buộc, từ 1 đến 50), `min_order` (tiền, mặc định 0, không âm), `valid_until` (ngày, bắt buộc), `is_used` (mặc định chưa dùng).
2. Thêm 3 mã trong một lệnh và trả về id: `DSC10` giảm 10%, không có đơn tối thiểu, hạn 31/12/2026; `SINHVIEN15` giảm 15%, đơn tối thiểu 2 triệu, hạn 30/11/2026; `BLACKFRIDAY` giảm 30%, đơn tối thiểu 10 triệu, hạn 28/11/2026.
3. Thử thêm mã `SALE70` giảm 70% và đọc thông báo lỗi.
4. Dùng UPSERT để "phát hành lại" `DSC10`: giảm 12%, hạn mới 31/01/2027.
5. Xóa các mã hết hạn trước 01/12/2026 (xem trước bằng SELECT), rồi xóa bảng nháp.

> Gợi ý: "Phát hành lại" một mã đã có là UPSERT: `ON CONFLICT (code) DO UPDATE`.

<details>
<summary>Đáp án</summary>

```sql
DROP TABLE IF EXISTS review_vouchers;
CREATE TABLE review_vouchers (
    voucher_id       INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code             VARCHAR(20)   NOT NULL UNIQUE,
    discount_percent INT           NOT NULL CHECK (discount_percent BETWEEN 1 AND 50),
    min_order        NUMERIC(12,0) NOT NULL DEFAULT 0 CHECK (min_order >= 0),
    valid_until      DATE          NOT NULL,
    is_used          BOOLEAN       NOT NULL DEFAULT FALSE
);

INSERT INTO review_vouchers (code, discount_percent, min_order, valid_until)
VALUES
    ('DSC10',       10,        0, '2026-12-31'),
    ('SINHVIEN15',  15,  2000000, '2026-11-30'),
    ('BLACKFRIDAY', 30, 10000000, '2026-11-28')
RETURNING voucher_id, code, discount_percent, min_order, is_used;
```

| voucher_id | code | discount_percent | min_order | is_used |
| --- | --- | --- | --- | --- |
| 1 | DSC10 | 10 | 0 | f |
| 2 | SINHVIEN15 | 15 | 2000000 | f |
| 3 | BLACKFRIDAY | 30 | 10000000 | f |

```sql
INSERT INTO review_vouchers (code, discount_percent, valid_until)
VALUES ('SALE70', 70, '2026-12-31');
```

```text
ERROR:  new row for relation "review_vouchers" violates check constraint "review_vouchers_discount_percent_check"
DETAIL:  Failing row contains (4, SALE70, 70, 0, 2026-12-31, f).
```

```sql
INSERT INTO review_vouchers (code, discount_percent, valid_until)
VALUES ('DSC10', 12, '2027-01-31')
ON CONFLICT (code) DO UPDATE
SET discount_percent = EXCLUDED.discount_percent,
    valid_until      = EXCLUDED.valid_until
RETURNING voucher_id, code, discount_percent, valid_until;
```

| voucher_id | code | discount_percent | valid_until |
| --- | --- | --- | --- |
| 1 | DSC10 | 12 | 2027-01-31 |

`DSC10` giữ nguyên `voucher_id = 1`: dòng cũ được cập nhật, không có dòng mới.

```sql
SELECT code, discount_percent, valid_until
FROM review_vouchers
WHERE valid_until < '2026-12-01'
ORDER BY valid_until;

DELETE FROM review_vouchers
WHERE valid_until < '2026-12-01'
RETURNING code;

DROP TABLE review_vouchers;
```

Xem trước và kết quả `RETURNING` đều là 2 mã:

| code | discount_percent | valid_until |
| --- | --- | --- |
| BLACKFRIDAY | 30 | 2026-11-28 |
| SINHVIEN15 | 15 | 2026-11-30 |

| code |
| --- |
| SINHVIEN15 |
| BLACKFRIDAY |

(Thứ tự dòng của `RETURNING` theo thứ tự dòng được xóa, không theo `ORDER BY` nào.)
</details>

**Bài 16 ([Thêm, sửa, xóa dữ liệu (INSERT, UPDATE, DELETE)](../../lessons/06-insert-update-delete.md)).** Sếp muốn tăng 3% giá (làm tròn đến nghìn) cho mọi sản phẩm thuộc danh mục `Chuột & Bàn phím`, chỉ biết tên danh mục. Làm đủ quy trình an toàn: xem trước, chạy `UPDATE ... FROM` trong transaction với `RETURNING`, kiểm tra số dòng. Ở bài ôn tập này, kết thúc bằng `ROLLBACK`.

<details>
<summary>Đáp án</summary>

Xem trước:

```sql
SELECT category_id FROM categories WHERE name = 'Chuột & Bàn phím';   -- 10

SELECT sku, name, price
FROM products
WHERE category_id = 10
ORDER BY sku;
```

| sku | name | price |
| --- | --- | --- |
| ACC-001 | Chuột Logitech G102 | 399000 |
| ACC-002 | Chuột Logitech MX Master 3S | 2490000 |
| ACC-003 | Bàn phím cơ Keychron K2 | 1890000 |
| ACC-009 | Lót chuột DSC XXL | 250000 |

Chạy thử:

```sql
BEGIN;

UPDATE products
SET price = ROUND(products.price * 1.03, -3)
FROM categories
WHERE categories.category_id = products.category_id
  AND categories.name = 'Chuột & Bàn phím'
RETURNING products.sku, products.name, products.price;

ROLLBACK;
```

| sku | name | price |
| --- | --- | --- |
| ACC-001 | Chuột Logitech G102 | 411000 |
| ACC-002 | Chuột Logitech MX Master 3S | 2565000 |
| ACC-003 | Bàn phím cơ Keychron K2 | 1947000 |
| ACC-009 | Lót chuột DSC XXL | 258000 |

psql báo `UPDATE 4`, khớp 4 dòng xem trước. Nếu là thật, thay `ROLLBACK` bằng `COMMIT`.
</details>
