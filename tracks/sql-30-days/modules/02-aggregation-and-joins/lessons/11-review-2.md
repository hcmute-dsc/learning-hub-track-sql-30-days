---
uid: "e3f16bfa-a4e2-4e64-b915-072bd3d656ce"
slug: "review-2"
title: "Ôn tập chương 2"
summary: "Bài tập tổng hợp chương 2: hàm tổng hợp, GROUP BY, HAVING và JOIN"
estimatedMinutes: 10
objectives:
  - "Tự kiểm tra mình đã nắm chắc phần nào của chương 2 và phần nào cần đọc lại."
  - "Viết được báo cáo đếm, cộng, trung bình theo nhóm, trên một bảng hoặc nhiều bảng ghép lại."
  - "Nhận ra và sửa được hai lỗi hay gặp: `COUNT(*)` với `LEFT JOIN`, và điều kiện ở `WHERE` biến `LEFT JOIN` thành `INNER JOIN`."
prerequisites:
  - "sql-30-days/aggregation-and-joins/aggregate-functions"
  - "sql-30-days/aggregation-and-joins/group-by-having"
  - "sql-30-days/aggregation-and-joins/join"
authors:
  - "github:TienNHM"
license: "MIT"
---

> **Tóm tắt:** Bài ôn tập chương 2. Không có kiến thức mới: bạn dùng lại hàm tổng hợp, `GROUP BY`, `HAVING` và các kiểu `JOIN` để giải 11 bài tập trên DSC Shop, chia ba mức độ, có đáp án và kết quả thật để tự chấm.

**Sau bài này bạn có thể:**

- Tự kiểm tra mình đã nắm chắc phần nào của chương 2 và phần nào cần đọc lại.
- Viết được báo cáo đếm, cộng, trung bình theo nhóm, trên một bảng hoặc nhiều bảng ghép lại.
- Nhận ra và sửa được hai lỗi hay gặp: `COUNT(*)` với `LEFT JOIN`, và điều kiện ở `WHERE` biến `LEFT JOIN` thành `INNER JOIN`.

**Cần biết trước:** [Hàm tổng hợp (COUNT, SUM, AVG, MIN, MAX)](08-aggregate-functions.md), [Nhóm dữ liệu với GROUP BY và HAVING](09-group-by-having.md), [Kết hợp nhiều bảng với JOIN](10-join.md).

## Cách làm bài

1. Mở psql hoặc Adminer, kết nối database `sql_challenge` (xem [setup/README.md](../../../setup/README.md)).
2. Tự viết truy vấn trước, chạy thử, rồi mới mở "Đáp án" để so. Kết quả của bạn phải khớp từng dòng (thứ tự dòng khớp khi đề có yêu cầu sắp xếp).
3. Tất cả bài chỉ đọc dữ liệu, không sửa gì.
4. Chỉ dùng kiến thức tới [Kết hợp nhiều bảng với JOIN](10-join.md): chưa dùng truy vấn con (subquery), CTE hay `CASE`. Các công cụ đó ở track [SQL trung cấp](/tracks/sql-intermediate).

Gợi ý tự chấm: làm đúng 8/11 bài trở lên là xong track SQL cơ bản. Sai bài nào, đọc lại bài học ghi trong ngoặc ở đầu bài đó.

## Quy ước dùng trong bài

- **Đơn đã thanh toán:** `status NOT IN ('pending', 'cancelled')`. Đơn `pending` chưa trả tiền, đơn `cancelled` đã hủy.
- **Doanh thu** của một dòng hàng: `quantity * unit_price * (1 - discount)`. Doanh thu của đơn, của tháng là tổng các dòng hàng tương ứng. Dùng `unit_price` (giá lúc mua), không dùng `products.price` (giá hiện tại).

## Ôn nhanh

| Bài | Ý chính cần nhớ |
| --- | --- |
| [Hàm tổng hợp](08-aggregate-functions.md) | `COUNT(*)` đếm mọi dòng, `COUNT(cot)` bỏ qua `NULL`, `COUNT(DISTINCT cot)` đếm giá trị khác nhau. `SUM`, `AVG`, `MIN`, `MAX` bỏ qua `NULL`; bảng rỗng thì `SUM` ra `NULL`, dùng `COALESCE` nếu cần số 0 |
| [GROUP BY và HAVING](09-group-by-having.md) | Mỗi cột trong `SELECT` hoặc nằm trong `GROUP BY`, hoặc nằm trong hàm tổng hợp. `WHERE` lọc dòng trước khi nhóm, `HAVING` lọc nhóm sau khi nhóm. Thứ tự: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY` |
| [JOIN](10-join.md) | `INNER JOIN` chỉ giữ dòng ghép được; `LEFT JOIN` giữ mọi dòng bảng trái. SELF JOIN ghép một bảng với chính nó. Anti-join: `LEFT JOIN ... WHERE b.khoa IS NULL`. JOIN hai bảng con vào cùng bảng cha rồi `SUM` sẽ bị nhân dòng |

Thứ tự thực thi logic của một câu `SELECT` là chìa khóa cho phần lớn lỗi ở chương này:

```mermaid
flowchart LR
    F["FROM / JOIN"] --> W["WHERE"] --> G["GROUP BY"] --> H["HAVING"] --> S["SELECT"] --> O["ORDER BY / LIMIT"]
```

## Lỗi thường gặp (tổng hợp chương 2)

| Lỗi | Ví dụ sai | Cách đúng |
| --- | --- | --- |
| Lọc hàm tổng hợp ở `WHERE` | `WHERE COUNT(*) >= 3` (báo lỗi) | `HAVING COUNT(*) >= 3` (Bài 6) |
| Nhóm theo tên thay vì khóa | `GROUP BY full_name` gộp hai khách cùng tên "Nguyễn Văn An" | `GROUP BY c.customer_id, c.full_name` (Bài 6) |
| `COUNT(*)` sau `LEFT JOIN` | nhóm không có dòng ghép vẫn đếm ra 1 | `COUNT(cot_ben_phai)`, ví dụ `COUNT(p.product_id)` (Bài 7, 10) |
| Điều kiện trên bảng phải đặt ở `WHERE` | `LEFT JOIN orders o ... WHERE o.status = 'delivered'` làm mất khách không có đơn | đưa điều kiện vào `ON`: `LEFT JOIN orders o ON ... AND o.status = 'delivered'` (Bài 10, 11) |
| JOIN hai bảng con rồi `SUM` | `orders JOIN order_items JOIN payments` rồi `SUM` cả hai | tổng hợp từng bảng con riêng ([JOIN, mục 10](10-join.md#10-bẫy-2-join-hai-bảng-con-rồi-sum-bị-nhân-dòng)) |

## Bài tập

Phần bài tập của bài này nằm ở bài tập [**Bài tập: Ôn tập chương 2**](../exercises/review-2-exercises/statement.md) ngay sau bài học.

## Tóm tắt

- Chọn đúng kiểu đếm: `COUNT(*)` đếm dòng, `COUNT(cot)` đếm giá trị khác `NULL`, `COUNT(DISTINCT cot)` đếm giá trị khác nhau.
- Thống nhất định nghĩa trước khi viết báo cáo (đơn nào được tính, doanh thu tính thế nào), và dùng lại ở mọi truy vấn.
- `WHERE` lọc dòng, `HAVING` lọc nhóm; nhóm theo khóa chính để không gộp nhầm hai thứ cùng tên.
- Muốn giữ cả nhóm "không có dữ liệu": đi từ bảng chính bằng `LEFT JOIN`, điều kiện của bảng phải đặt trong `ON`, đếm bằng `COUNT(cot)` và thay `NULL` bằng `COALESCE`.
- Học tiếp: track [SQL trung cấp](/tracks/sql-intermediate) với subquery, CTE, `UNION` và `CASE`, những thứ giúp viết các báo cáo khó hơn trong một câu.
