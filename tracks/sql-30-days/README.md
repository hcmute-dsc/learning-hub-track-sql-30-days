# SQL cơ bản: truy vấn dữ liệu

Bước đầu với SQL trên PostgreSQL 16 và bộ dữ liệu DSC Shop: đọc, lọc, sắp xếp, thêm sửa xóa dữ liệu, rồi tổng hợp và kết hợp nhiều bảng.

Nguồn: [hcmute-dsc/sql-challenge](https://github.com/hcmute-dsc/sql-challenge) @ `6ae7152` (giấy phép MIT), nhập bằng `tools/import-sql-challenge.mjs`. Sửa nội dung tại đây; nếu nhập lại từ nguồn, các chỉnh sửa tại đây sẽ bị ghi đè.

## Chuẩn bị môi trường

Cần Docker. Trong thư mục này chạy `docker compose up -d`, xem [setup/README.md](setup/README.md).

## Mục lục

### Chương 1: Nền tảng và truy vấn đơn giản

- [Giới thiệu SQL, RDBMS và môi trường thực hành](modules/01-foundations/lessons/01-intro-to-sql-and-dbms.md)
- [Bảng, kiểu dữ liệu và ràng buộc](modules/01-foundations/lessons/02-table-structure-and-data-types.md)
- [SELECT và WHERE, truy vấn và lọc dữ liệu](modules/01-foundations/lessons/03-select-where.md)
- [ORDER BY và LIMIT, sắp xếp và phân trang](modules/01-foundations/lessons/04-order-by-limit.md)
- [Toán tử, biểu thức và hàm thường dùng](modules/01-foundations/lessons/05-operators-expressions.md)
- [Thêm, sửa, xóa dữ liệu (INSERT, UPDATE, DELETE)](modules/01-foundations/lessons/06-insert-update-delete.md)
- [Ôn tập chương 1](modules/01-foundations/lessons/07-review-1.md)

### Chương 2: Tổng hợp và kết hợp dữ liệu

- [Hàm tổng hợp (COUNT, SUM, AVG, MIN, MAX)](modules/02-aggregation-and-joins/lessons/08-aggregate-functions.md)
- [Nhóm dữ liệu với GROUP BY và HAVING](modules/02-aggregation-and-joins/lessons/09-group-by-having.md)
- [Kết hợp nhiều bảng với JOIN](modules/02-aggregation-and-joins/lessons/10-join.md)
- [Ôn tập chương 2](modules/02-aggregation-and-joins/lessons/11-review-2.md)

## Học tiếp

Các phần sau đã tách thành track riêng (learning-hub-content#58), học theo thứ tự:

1. [SQL trung cấp](https://learn.hcmute-dsc.io.vn/tracks/sql-intermediate): subquery, UNION, CASE, window function, CTE đệ quy, nhập xuất dữ liệu, thiết kế database.
2. [SQL: database objects](https://learn.hcmute-dsc.io.vn/tracks/sql-database-objects): index, transaction, function, trigger, view, EXPLAIN.
3. [SQL trong thực tế](https://learn.hcmute-dsc.io.vn/tracks/sql-in-practice): JSON, kết nối từ ứng dụng, dữ liệu lớn, tối ưu, bảo mật, dự án cuối.
