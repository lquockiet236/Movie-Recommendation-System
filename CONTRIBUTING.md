# Đóng góp cho Movie Recommendation System

Cảm ơn bạn đã quan tâm đóng góp cho dự án. Hướng dẫn này giúp thiết lập môi
trường, kiểm tra thay đổi và gửi pull request.

## Thiết lập môi trường

Cần Python 3.12 trở lên. Trong thư mục gốc repository:

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
```

### Linux/macOS

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
```

TMDB token không cần thiết cho các luồng chạy model offline. Nếu cần kiểm thử
chức năng TMDB, đặt `TMDB_ACCESS_TOKEN` trong môi trường local; không ghi token
vào source hoặc commit `.env`. Không sử dụng database local có dữ liệu cá nhân
trong pull request.

## Kiểm tra thay đổi

Chạy các kiểm tra phù hợp với phần code đã sửa:

```powershell
python manage.py check
python manage.py migrate --check
python manage.py test
```

Nếu thay đổi Python, có thể chạy Ruff (cài riêng nếu chưa có):

```powershell
python -m pip install ruff
ruff check .
```

Thay đổi cấu hình production nên được kiểm tra thêm với:

```powershell
python manage.py check --deploy
```

Lệnh trên cần môi trường `DEBUG=False`, `SECRET_KEY` hợp lệ và cấu hình host
phù hợp. Không đưa secret thật vào log hoặc nội dung pull request.

## Hướng dẫn theo khu vực

- `movie_recommendation/`: settings, URL gốc, ASGI và WSGI.
- `recommender/`: views, dịch vụ TMDB, model dữ liệu, templates và migrations.
- `recommender/tests*.py`: kiểm thử ứng dụng, gợi ý và đánh giá.
- `training/`: huấn luyện, suy luận và hướng dẫn dữ liệu.
- `demo_model/`: model mẫu được dùng cho suy luận offline.
- `data/`, `models_*/`: dataset và model đã huấn luyện.

Khi sửa Django model, tạo migration và kiểm tra bằng
`python manage.py migrate --check`. Khi đổi định dạng model, cập nhật loader,
code huấn luyện, model mẫu và hướng dẫn liên quan đồng bộ với nhau.

Không gọi TMDB thật trong unit test; mock service hoặc HTTP response. Thay đổi
liên quan đến dữ liệu Parquet, NumPy, trạng thái tải model hoặc API nên có test
bao phủ hành vi mới và các trường hợp lỗi liên quan.

## Pull request

- Giữ mỗi pull request tập trung vào một thay đổi.
- Mô tả vấn đề, cách giải quyết và hành vi có thể ảnh hưởng người dùng.
- Cập nhật test và tài liệu liên quan khi thay đổi chức năng, cấu hình hoặc
  lệnh chạy.
- Cập nhật mục `[Unreleased]` trong `CHANGELOG.md` cho thay đổi đáng chú ý.
- Ghi lại các lệnh kiểm tra đã chạy và kết quả trong mô tả pull request.
- Với thay đổi giao diện, đính kèm ảnh trước/sau nếu phù hợp.
- Không đưa `.env`, `db.sqlite3`, token, Django secret hoặc dữ liệu người dùng
  vào commit.

## Báo lỗi và vấn đề bảo mật

Khi báo lỗi, nêu phiên bản Python/hệ điều hành, các bước tái hiện, kết quả mong
đợi và log đã loại bỏ secret. Không gửi token hoặc thông tin tài khoản.

Vấn đề bảo mật cần được báo cáo riêng theo [SECURITY.md](SECURITY.md), không
đăng chi tiết có thể khai thác trong issue công khai.

## Dữ liệu TMDB

TMDB cung cấp dữ liệu phim và poster cho một số tính năng. License của repository
chỉ áp dụng cho mã nguồn; contributor cần bảo đảm thay đổi không ngụ ý rằng
TMDB chứng thực dự án hoặc cấp quyền phân phối dữ liệu/hình ảnh.
