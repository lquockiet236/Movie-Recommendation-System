# Movie Recommendation System

Ứng dụng web gợi ý và khám phá phim, xây dựng bằng Django. Dự án có model mẫu
để chạy gợi ý offline ngay sau khi cài đặt; có thể bật TMDB để duyệt dữ liệu
phim trực tuyến và cá nhân hóa trải nghiệm.

## Tính năng

- Tìm phim tương tự theo tên, hỗ trợ tìm gần đúng.
- Duyệt, tìm kiếm và lọc phim theo thể loại hoặc năm.
- Xem thông tin phim, lưu yêu thích và đánh giá sau khi đăng nhập.
- Gợi ý cá nhân hóa dựa trên yêu thích, đánh giá và lịch sử tương tác.
- Chạy suy luận offline với model trong `demo_model/`.
- Thu thập dữ liệu TMDB và huấn luyện model mới bằng các lệnh trong `training/`
  và `recommender/management/commands/`.

## Công nghệ

- Python 3.12+
- Django 6, Gunicorn và WhiteNoise
- NumPy, pandas, PyArrow và SciPy
- SQLite cho tài khoản và dữ liệu tương tác
- TMDB API tùy chọn cho dữ liệu phim trực tuyến

## Cài đặt và chạy local

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### Linux/macOS

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Mở <http://127.0.0.1:8000/>. Ứng dụng có thể dùng model offline mà không cần
TMDB token. Để bật TMDB, thiết lập token trong môi trường trước khi chạy server:

```powershell
$env:TMDB_ACCESS_TOKEN = "your-tmdb-read-access-token"
python manage.py runserver
```

```bash
export TMDB_ACCESS_TOKEN="your-tmdb-read-access-token"
python manage.py runserver
```

`TMDB_ACCESS_TOKEN` là tên biến môi trường chính xác được ứng dụng sử dụng.
Không ghi token hoặc `SECRET_KEY` vào mã nguồn hay commit file `.env`. File
`.env.example` chỉ để tham khảo; Django không tự nạp `.env`.

## Các trang và API chính

| Đường dẫn | Chức năng |
|---|---|
| `/movies/` | Duyệt, tìm kiếm và lọc phim |
| `/movies/<tmdb_id>/` | Chi tiết phim |
| `/recommendation` | Tìm phim tương tự từ tên phim |
| `/for-you/` | Gợi ý cá nhân hóa (yêu cầu đăng nhập) |
| `/favorites/` | Phim yêu thích |
| `/accounts/login/`, `/accounts/signup/` | Đăng nhập và đăng ký |
| `/api/search/?q=matrix` | Tìm kiếm/autocomplete |
| `/api/model-status/` | Trạng thái model |
| `/api/health/` | Health check |

TMDB là tùy chọn. Khi không có token, các chức năng cần dữ liệu trực tuyến có
thể bị giới hạn; gợi ý dựa trên model offline vẫn sử dụng được.

## Model và dữ liệu

`demo_model/` là model mẫu dùng để chạy ứng dụng. Các thư mục model và dữ liệu
huấn luyện hiện có trong repository cũng được giữ lại để có thể tải cùng source.
Nếu muốn chỉ định model khác, đặt `MODEL_DIR`:

```powershell
$env:MODEL_DIR = "models_tmdb_20261126_115559"
python manage.py runserver
```

Để huấn luyện model từ dataset dạng TMDB, cài dependencies bổ sung:

```powershell
python -m pip install -r requirements-train.txt
python training/train.py .\data\tmdb_training_dataset.csv -o .\models
```

Có thể thu thập dữ liệu từ TMDB rồi huấn luyện model trong một bước:

```powershell
$env:TMDB_ACCESS_TOKEN = "your-tmdb-read-access-token"
python manage.py collect_train_tmdb --max-movies 1000 --quality medium
```

Xem [training/guide.md](training/guide.md) để biết định dạng dữ liệu và các tùy
chọn huấn luyện. File `.pkl` chỉ dùng trong một số luồng huấn luyện; runtime
phục vụ gợi ý đọc JSON, Parquet và NumPy, không nạp pickle.

## Kiểm tra

```powershell
python manage.py check
python manage.py test
```

## Chạy bằng Docker

```powershell
$secret = python -c "import secrets; print(secrets.token_urlsafe(50))"
docker build -t movie-recommendation-system .
docker run --rm -p 8000:8000 `
  -e "SECRET_KEY=$secret" `
  -e "ALLOWED_HOSTS=localhost,127.0.0.1" `
  -e "SECURE_SSL_REDIRECT=False" `
  movie-recommendation-system
```

Để bật TMDB trong container, truyền `TMDB_ACCESS_TOKEN` qua tùy chọn `-e`;
không đưa token vào Dockerfile. `SECURE_SSL_REDIRECT=False` chỉ phù hợp chạy
local qua HTTP. Project cũng có cấu hình deploy trong [render.yaml](render.yaml).

## Cấu trúc repository

```text
movie_recommendation/   Cấu hình Django, URL và WSGI
recommender/            Ứng dụng, views, templates, migrations và tests
training/               Huấn luyện và inference model
demo_model/             Model offline mẫu
models_*/               Các model đã huấn luyện
data/                   Dataset huấn luyện
assets/                 Tài nguyên minh họa
requirements.txt        Dependencies chạy ứng dụng
requirements-train.txt  Dependencies huấn luyện
```

Git không bỏ qua dataset CSV, model đã huấn luyện hay file `.pkl`, nên các file
này sẽ được đưa vào commit khi được thêm vào Git. `.gitignore` vẫn loại trừ
`.env` và `db.sqlite3`: database local có thể chứa tài khoản và lịch sử tương
tác cá nhân. Cache, môi trường ảo và file build cũng không phải source project.

## Tài liệu và quyền sử dụng dữ liệu

- [Hướng dẫn huấn luyện](training/guide.md)
- [Hướng dẫn đóng góp](CONTRIBUTING.md)
- [Lịch sử thay đổi](CHANGELOG.md)
- [Chính sách bảo mật](SECURITY.md)

Dữ liệu phim/poster được lấy hoặc dẫn xuất từ TMDB. Sản phẩm sử dụng TMDB API
nhưng không được TMDB chứng thực hay chứng nhận. MIT license áp dụng cho mã
nguồn, không cấp quyền phân phối dữ liệu hoặc hình ảnh TMDB. Xem
[điều khoản TMDB](https://www.themoviedb.org/api-terms-of-use).
