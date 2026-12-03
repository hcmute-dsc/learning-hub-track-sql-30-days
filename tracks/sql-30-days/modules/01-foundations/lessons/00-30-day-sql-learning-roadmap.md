---
uid: "4fd6ff0e-8461-5bb9-8fea-a9999d5ac739"
slug: "30-day-sql-learning-roadmap"
title: "Lộ trình 30 ngày học SQL"
estimatedMinutes: 15
objectives:
  - "Biết khóa học có những chặng nào và mỗi chặng học gì."
  - "Dựng xong môi trường thực hành (PostgreSQL 16 + dữ liệu DSC Shop) trước khi vào Ngày 1."
  - "Biết cách học một bài: đọc, chạy lại ví dụ, tự làm bài tập rồi mới mở đáp án."
prerequisites: []
authors:
  - "github:TienNHM"
license: "MIT"
---

> **Tóm tắt:** Trang này là bản đồ của cả khóa: 30 bài chia thành 4 chặng, từ câu `SELECT` đầu tiên đến index, transaction, window function, tối ưu truy vấn và bảo mật, kết thúc bằng một [dự án cuối khóa](/exercises/1b5cf7e7-fc28-5df4-ac51-c40c88aa39c2). Cả khóa dùng một hệ quản trị duy nhất là PostgreSQL 16 và một bộ dữ liệu chung là cửa hàng DSC Shop, nên mọi ví dụ đều chạy được trên máy bạn.

**Sau bài này bạn có thể:**

- Biết mỗi ngày học gì, ngày nào phụ thuộc ngày nào.
- Dựng xong môi trường thực hành (PostgreSQL 16 + dữ liệu DSC Shop) trước khi vào [Ngày 1](01-intro-to-sql-and-dbms.md).
- Biết cách học một bài: đọc, chạy lại ví dụ, tự làm bài tập rồi mới mở đáp án.

## Khóa học này dùng gì

| Thành phần | Lựa chọn | Vì sao |
| --- | --- | --- |
| DBMS | PostgreSQL 16 | Miễn phí, bám sát chuẩn SQL, có đủ mọi thứ khóa học cần: CTE, window function, `FULL JOIN`, `INTERSECT`/`EXCEPT`, JSONB, partition, `EXPLAIN ANALYZE` |
| Dữ liệu | DSC Shop, cửa hàng đồ công nghệ: 7 bảng `categories`, `products`, `customers`, `employees`, `orders`, `order_items`, `payments` | Một bộ dữ liệu cho cả khóa, nên bài sau dùng lại được những gì bài trước đã khám phá |
| Dữ liệu lớn | Schema `perf`: 100.000 khách, 1.000.000 đơn hàng | Dùng cho các bài hiệu năng ([Ngày 4](04-order-by-limit.md), [15](/lessons/5e972586-b489-513f-b017-17ea2a430910), [19](/lessons/95cfcf3a-d50e-5110-9e23-8439de6da65d), [20](/lessons/bbcd36c9-a5cb-59d9-b3fb-91978307dd3f), [21](/lessons/101ec2e5-daa9-5c01-af54-3acd1c096d3d), [25](/lessons/83a55adc-9121-56fb-8db2-be6597070c95), [28](/lessons/3d1620b6-aaf6-5983-a916-0f2d070b6113)) |
| Công cụ | `psql` (dòng lệnh) và Adminer (web), tùy chọn DBeaver/pgAdmin/VS Code | `psql` có sẵn trong mọi bản cài PostgreSQL |

Khi cú pháp PostgreSQL khác hẳn MySQL hoặc SQL Server (ví dụ `LIMIT` và `TOP`, `IDENTITY` và `AUTO_INCREMENT`), bài học có một hộp **Ghi chú dialect** ngắn để bạn không bỡ ngỡ khi gặp hệ khác ngoài đời.

## Chuẩn bị môi trường

Làm phần này trước [Ngày 1](01-intro-to-sql-and-dbms.md). Hướng dẫn đầy đủ nằm ở [setup/README.md](../../../setup/README.md); tóm tắt như sau.

**Cách 1: Docker (khuyến nghị).** Cài [Docker Desktop](https://www.docker.com/products/docker-desktop/), tải **Bộ file cài đặt** (`sql-30-days-setup.zip`) ở [tab Chuẩn bị máy](../../../docs/setup.md#2-tải-bộ-file-cài-đặt) của lộ trình, giải nén, mở terminal trong thư mục `sql-30-days` vừa giải nén (nơi có `docker-compose.yml`), rồi chạy:

```sh
docker compose up -d
```

Mọi lệnh `docker compose ...` và đường dẫn `setup/...` trong khóa học đều chạy từ thư mục `sql-30-days` này.

Bạn có PostgreSQL 16 ở `localhost:5432` (user `postgres`, mật khẩu `postgres`, database `sql_challenge`) đã nạp sẵn dữ liệu DSC Shop, và giao diện web Adminer ở <http://localhost:8080>.

**Cách 2: cài PostgreSQL trực tiếp.** Cài PostgreSQL 16 trở lên từ <https://www.postgresql.org/download/>, tạo database `sql_challenge` rồi nạp hai file `setup/init/01_schema.sql` và `setup/init/02_seed.sql` (lệnh cụ thể ở [setup/README.md](../../../setup/README.md#cách-2-cài-postgresql-trực-tiếp)).

Kiểm tra nhanh: mở `psql` và chạy

```sh
docker compose exec db psql -U postgres -d sql_challenge
```

```sql
SELECT version();
```

Nếu dòng kết quả bắt đầu bằng `PostgreSQL 16` là xong. [Ngày 1](01-intro-to-sql-and-dbms.md) sẽ đi kỹ từng bước và giải thích các công cụ.

Hai việc sẽ cần về sau, chưa phải làm ngay:

- Trước [Ngày 4](04-order-by-limit.md) (phần đo phân trang), chậm nhất trước [Ngày 15](/lessons/5e972586-b489-513f-b017-17ea2a430910): nạp dữ liệu lớn bằng `setup/perf_seed.sql` (xem mục "Dữ liệu lớn cho các bài hiệu năng" trong [setup/README.md](../../../setup/README.md#dữ-liệu-lớn-cho-các-bài-hiệu-năng)).
- Bất cứ khi nào lỡ sửa hỏng dữ liệu: chạy lại script init theo mục "Làm lại từ đầu" trong [setup/README.md](../../../setup/README.md#làm-lại-từ-đầu).

## Cách học mỗi bài

Mọi bài (trừ bài ôn tập và bài đọc) có cùng khung:

1. **Tóm tắt** và **Sau bài này bạn có thể**: đọc để biết đích đến.
2. **Cần biết trước**: các bài phải học xong trước. Học theo thứ tự là đủ.
3. **Phần lý thuyết**: mỗi khái niệm đi từ trực giác, đến cú pháp, đến ví dụ trên DSC Shop, kèm kết quả thật. Hãy gõ lại và chạy từng ví dụ, so với bảng kết quả trong bài.
4. **Lỗi thường gặp**: các bẫy hay gặp, có ví dụ sai và cách sửa.
5. **Bài tập** chia ba mức Cơ bản, Vận dụng, Thử thách. Tự làm trước, sau đó mới bấm "Đáp án".
6. **Tóm tắt** và **Đọc thêm**.

Khoảng 1 đến 2 giờ mỗi ngày là vừa. Không cần học liền 30 ngày; quan trọng là làm hết bài tập và bài ôn tập trước khi sang chặng mới.

## Bốn chặng

Khóa học chia thành 4 chặng, mỗi chặng là một chương trên trang lộ trình, mỗi bài ứng với một ngày:

1. **[Ngày 1-7](01-intro-to-sql-and-dbms.md): Nền tảng và truy vấn đơn giản.** Bảng và kiểu dữ liệu, `SELECT`, `WHERE`, `ORDER BY`, hàm thường dùng, thêm/sửa/xóa dữ liệu.
2. **[Ngày 8-14](../../02-aggregation-and-joins/lessons/08-aggregate-functions.md): Tổng hợp và kết hợp dữ liệu.** Hàm tổng hợp, `GROUP BY`, `JOIN`, truy vấn con và CTE, `UNION`, `CASE`.
3. **[Ngày 15-21](/lessons/5e972586-b489-513f-b017-17ea2a430910): Index, transaction và các đối tượng database.** Index, transaction, function, trigger, view, `EXPLAIN`.
4. **[Ngày 22-30](/lessons/fb9f69ca-9e06-5127-853e-0386075566c7): SQL trong thực tế.** JSONB, kết nối từ ứng dụng, CSV, dữ liệu lớn, thiết kế, tối ưu, window function, bảo mật, rồi [dự án cuối khóa](/exercises/1b5cf7e7-fc28-5df4-ac51-c40c88aa39c2).

[Ngày 7](07-review-1.md), [14](../../02-aggregation-and-joins/lessons/14-review-2.md) và [21](/lessons/101ec2e5-daa9-5c01-af54-3acd1c096d3d) là bài ôn tập. Học xong chương nào thì làm hết bài tập của chương đó rồi mới sang chương sau.

## Các chủ đề xuyên suốt

Vài chủ đề không nằm gọn trong một ngày mà được học dần:

| Chủ đề | Học ở |
| --- | --- |
| NULL | [Ngày 2](02-table-structure-and-data-types.md) (`NOT NULL`), [Ngày 3](03-select-where.md) (`IS NULL`, logic ba trị), [Ngày 5](05-operators-expressions.md) (`COALESCE`, `NULLIF`), [Ngày 8](../../02-aggregation-and-joins/lessons/08-aggregate-functions.md) (NULL trong hàm tổng hợp), [Ngày 10](../../02-aggregation-and-joins/lessons/10-join.md) (`LEFT JOIN` sinh NULL), [Ngày 11](/lessons/b6103102-58b2-59ef-b904-f6164e82dda0) (bẫy `NOT IN`) |
| Thứ tự thực thi logic của câu `SELECT` | [Ngày 3](03-select-where.md) (`FROM` → `WHERE` → `SELECT`), [Ngày 4](04-order-by-limit.md) (`ORDER BY`, `LIMIT`), [Ngày 9](../../02-aggregation-and-joins/lessons/09-group-by-having.md) (đầy đủ với `GROUP BY`, `HAVING`) |
| Hiệu năng | [Ngày 15](/lessons/5e972586-b489-513f-b017-17ea2a430910) (index) → [Ngày 20](/lessons/bbcd36c9-a5cb-59d9-b3fb-91978307dd3f) (đọc plan) → [Ngày 28](/lessons/3d1620b6-aaf6-5983-a916-0f2d070b6113) (tối ưu), cùng đo trên schema `perf` |
| Ràng buộc và thiết kế | [Ngày 2](02-table-structure-and-data-types.md) (ràng buộc) → [Ngày 18](/lessons/989b8b1f-0750-5a71-aa0b-21f1ad8cc4d7) (trigger) → [Ngày 27](/lessons/512c519e-bbb8-5194-a4fa-a48ad1db1338) (chuẩn hóa) → [dự án cuối khóa](/exercises/1b5cf7e7-fc28-5df4-ac51-c40c88aa39c2) |
| An toàn dữ liệu | [Ngày 6](06-insert-update-delete.md) (`BEGIN ... ROLLBACK`) → [Ngày 16](/lessons/84a63e85-799f-5df7-8158-499d77fbdcb4) (transaction) → [Ngày 23](/lessons/0b4131f9-7ef0-5b68-b628-ea29ac9fb40d) (truy vấn tham số hóa) → [Ngày 30](/lessons/aed122a8-95bc-5eac-bd3e-08ba93cc624d) (quyền, injection, backup) |

## Tóm tắt

- 30 bài, 4 chặng, 3 bài ôn tập ([Ngày 7](07-review-1.md), [14](../../02-aggregation-and-joins/lessons/14-review-2.md), [21](/lessons/101ec2e5-daa9-5c01-af54-3acd1c096d3d)) và một [dự án cuối khóa](/exercises/1b5cf7e7-fc28-5df4-ac51-c40c88aa39c2).
- Chỉ dùng PostgreSQL 16 và bộ dữ liệu DSC Shop; khác biệt với MySQL/SQL Server được ghi trong hộp "Ghi chú dialect".
- Dựng môi trường trước [Ngày 1](01-intro-to-sql-and-dbms.md) theo [setup/README.md](../../../setup/README.md); Docker là cách nhanh nhất.
- Mỗi bài: chạy lại ví dụ, tự làm bài tập rồi mới xem đáp án.

## Đọc thêm

- [setup/README.md](../../../setup/README.md): cài đặt, sơ đồ dữ liệu DSC Shop và các điểm "chưa sạch" cố ý trong dữ liệu.
- [Tài liệu chính thức PostgreSQL 16](https://www.postgresql.org/docs/16/index.html), đặc biệt phần [Tutorial](https://www.postgresql.org/docs/16/tutorial.html).
