# Lịch sử thay đổi

Các thay đổi đáng chú ý của Movie Recommendation System được ghi tại đây.

## [Unreleased]

### Changed

- Điều chỉnh `.gitignore` để dataset, model đã huấn luyện và artifact `.pkl`
  không còn bị loại khỏi Git.
- Viết lại hướng dẫn dự án, đóng góp và lịch sử thay đổi theo cấu trúc hiện tại.

### Security

- Tiếp tục loại trừ `.env` và database SQLite local khỏi Git. Không commit
  `TMDB_ACCESS_TOKEN`, `SECRET_KEY` hoặc dữ liệu tài khoản.

### Chức năng hiện có

- Ứng dụng Django hỗ trợ khám phá phim, gợi ý tương tự và gợi ý cá nhân hóa.
- Có thể chạy offline với model mẫu trong `demo_model/`; TMDB API là tùy chọn.
- Có lệnh thu thập dữ liệu TMDB, huấn luyện và đánh giá model.
- Hỗ trợ triển khai qua Docker hoặc Render.
