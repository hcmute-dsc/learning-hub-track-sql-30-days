# 30 ngày học SQL

Lộ trình học SQL trong 30 ngày với PostgreSQL 16 và bộ dữ liệu DSC Shop: từ SELECT cơ bản tới index, transaction, window function, tối ưu truy vấn và bảo mật.

Nguồn: [hcmute-dsc/sql-challenge](https://github.com/hcmute-dsc/sql-challenge) @ `6ae7152` (giấy phép MIT), nhập bằng `tools/import-sql-challenge.mjs`. Sửa nội dung tại đây; nếu nhập lại từ nguồn, các chỉnh sửa tại đây sẽ bị ghi đè.

## Chuẩn bị môi trường

Cần Docker. Trong thư mục này chạy `docker compose up -d`, xem [setup/README.md](setup/README.md).

## Mục lục

### Chặng 1: Nền tảng và truy vấn đơn giản

- [Lộ trình 30 ngày học SQL](modules/01-foundations/lessons/00-30-day-sql-learning-roadmap.md)
- [Ngày 1: Giới thiệu SQL, RDBMS và môi trường thực hành](modules/01-foundations/lessons/01-intro-to-sql-and-dbms.md)
- [Ngày 2: Bảng, kiểu dữ liệu và ràng buộc](modules/01-foundations/lessons/02-table-structure-and-data-types.md)
- [Ngày 3: SELECT và WHERE, truy vấn và lọc dữ liệu](modules/01-foundations/lessons/03-select-where.md)
- [Ngày 4: ORDER BY và LIMIT, sắp xếp và phân trang](modules/01-foundations/lessons/04-order-by-limit.md)
- [Ngày 5: Toán tử, biểu thức và hàm thường dùng](modules/01-foundations/lessons/05-operators-expressions.md)
- [Ngày 6: Thêm, sửa, xóa dữ liệu (INSERT, UPDATE, DELETE)](modules/01-foundations/lessons/06-insert-update-delete.md)
- [Ngày 7: Ôn tập 1 (Ngày 1 đến 6)](modules/01-foundations/lessons/07-review-1.md)

### Chặng 2: Tổng hợp và kết hợp dữ liệu

- [Ngày 8: Hàm tổng hợp (COUNT, SUM, AVG, MIN, MAX)](modules/02-aggregation-and-joins/lessons/08-aggregate-functions.md)
- [Ngày 9: Nhóm dữ liệu với GROUP BY và HAVING](modules/02-aggregation-and-joins/lessons/09-group-by-having.md)
- [Ngày 10: Kết hợp nhiều bảng với JOIN](modules/02-aggregation-and-joins/lessons/10-join.md)
- [Ngày 14: Ôn tập 2 - Báo cáo trên DSC Shop](modules/02-aggregation-and-joins/lessons/14-review-2.md)

## Học tiếp

Các phần sau đã tách thành track riêng (learning-hub-content#58), học theo thứ tự:

1. [SQL trung cấp](https://learn.hcmute-dsc.io.vn/tracks/sql-intermediate): subquery, UNION, CASE, window function, CTE đệ quy, nhập xuất dữ liệu, thiết kế database.
2. [SQL: database objects](https://learn.hcmute-dsc.io.vn/tracks/sql-database-objects): index, transaction, function, trigger, view, EXPLAIN.
3. [SQL trong thực tế](https://learn.hcmute-dsc.io.vn/tracks/sql-in-practice): JSON, kết nối từ ứng dụng, dữ liệu lớn, tối ưu, bảo mật, dự án cuối.
