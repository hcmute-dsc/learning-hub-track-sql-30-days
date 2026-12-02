## Khi review bài này

Chấm theo rubric trong đề để các mentor chấm giống nhau. Làm theo thứ tự:

1. Dựng database sạch và chạy script của thành viên. Mở terminal ở thư mục `sql-30-days` (nơi có `docker-compose.yml`), chép repo của thành viên vào thư mục con `bai-nop/`, rồi chạy:

```sh
docker compose exec -T db psql -U postgres -c "DROP DATABASE IF EXISTS cham_bai" -c "CREATE DATABASE cham_bai"
```

PowerShell không có dấu `<` để đẩy file vào lệnh, nên trên Windows chép file vào container rồi cho `psql` đọc bằng `-f`:

```powershell os=windows
docker compose cp bai-nop/db/01_schema.sql db:/tmp/01_schema.sql
docker compose cp bai-nop/db/02_seed.sql db:/tmp/02_seed.sql
docker compose exec db psql -U postgres -d cham_bai -v ON_ERROR_STOP=1 -f /tmp/01_schema.sql
docker compose exec db psql -U postgres -d cham_bai -v ON_ERROR_STOP=1 -f /tmp/02_seed.sql
```

```sh os=macos,linux
docker compose exec -T db psql -U postgres -d cham_bai -v ON_ERROR_STOP=1 < bai-nop/db/01_schema.sql
docker compose exec -T db psql -U postgres -d cham_bai -v ON_ERROR_STOP=1 < bai-nop/db/02_seed.sql
```

`ON_ERROR_STOP=1` làm psql dừng ngay ở lỗi đầu tiên, nên bạn biết chắc script có chạy trọn vẹn hay không. Database `cham_bai` mới tạo không có sẵn `search_path` và `timezone = 'Asia/Ho_Chi_Minh'` như `sql_challenge`; nếu README của thành viên yêu cầu, đặt bằng `ALTER DATABASE cham_bai SET ...` trước khi chạy script.

2. Chạy `queries/bao-cao.sql` tương tự, đối chiếu vài kết quả với dữ liệu seed bằng cách tự đếm tay trên 1-2 câu.
3. Tìm nhanh lỗi SQL injection trong `app/`: mọi chỗ gọi `execute`/`query` mà chuỗi SQL được tạo bằng f-string, `+` hoặc template string có biến từ request.
4. Mở `perf/explain.md`: số dòng của bảng lớn có đủ không, có cả "trước" và "sau" không, kiểu scan có đổi không.
5. Chọn 2 truy vấn và 1 quyết định thiết kế, hỏi thành viên giải thích trong mục "Trao đổi với mentor" (đề có nói trước việc này). Không giải thích được thì tiêu chí tương ứng hạ một mức.
6. Ghi điểm từng tiêu chí kèm 1 câu nhận xét; nhận xét quan trọng hơn con số với người học.

## Góp ý nên tránh

- Đòi đúng lịch 7 bước trong đề. Thành viên tự học theo tốc độ riêng; chỉ chấm bài nộp.
