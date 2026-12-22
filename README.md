# BookStoreManagement (quanly-nhasach)

Ứng dụng web quản lý nhà sách xây dựng bằng **Flask**, **SQLite / PostgreSQL**, **SQLAlchemy** và **Alembic**, phục vụ đồ án cuối kỳ học phần **Phần mềm Mã nguồn mở** — Trường Đại học Khoa học, Đại học Huế (Học kỳ I, 2026–2027).

## Tính năng chính
- **Trang cửa hàng (Shop):** Xem danh sách sách, chi tiết sách, giỏ hàng, đặt hàng.
- **Trang quản trị (Admin):** Quản lý sách, thể loại, đơn hàng và trạng thái đơn hàng.
- **REST API (đang phát triển - Giai đoạn 3):** Quản lý tài nguyên sách, thể loại, đơn hàng có xác thực bằng token.

## Yêu cầu môi trường
- Python **3.12**
- Git

## Cài đặt và chạy thử trên máy cục bộ

```powershell
# 1. Clone repository
git clone [https://github.com/lephi-bao/BookStoreManagement.git](https://github.com/lephi-bao/BookStoreManagement.git)
cd BookStoreManagement

# 2. Tạo và kích hoạt môi trường ảo Python 3.12
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Cài đặt thư viện
pip install -r requirements.txt

# 4. Tạo tệp biến môi trường từ mẫu
Copy-Item .env.example .env
# (Chỉnh sửa SECRET_KEY và API_TOKEN trong tệp .env)

# 5. Khởi tạo cơ sở dữ liệu và dữ liệu mẫu
flask db upgrade
python seed.py

# 6. Chạy ứng dụng
flask run
```

## Kiểm thử & Chất lượng mã nguồn
```powershell
ruff format --check .
ruff check .
pytest
```

## Tài liệu cộng đồng & Giấy phép
- Hướng dẫn đóng góp: [CONTRIBUTING.md](CONTRIBUTING.md)
- Quy tắc ứng xử: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Chính sách bảo mật: [SECURITY.md](SECURITY.md)
- Giấy phép mã nguồn: [LICENSE](LICENSE) (MIT License)