# Hướng dẫn đóng góp (Contributing)

Cảm ơn bạn đã quan tâm và đóng góp cho **BookStoreManagement**. Vui lòng tuân thủ các quy ước sau để giữ mã nguồn sạch và dễ bảo trì.

## Quy trình Git & Pull Request
1. **Không push trực tiếp lên `main`.**
2. Tạo nhánh mới từ `main` theo quy ước đặt tên:
   - `feat/...`: tính năng mới
   - `fix/...`: sửa lỗi
   - `style/...`: định dạng, lint (Ruff)
   - `test/...`: bổ sung kiểm thử
   - `ci/...`: cấu hình GitHub Actions / Docker
   - `docs/...`: tài liệu
3. Chia nhỏ commit với thông điệp rõ ràng (ví dụ: `docs: add community files`).
4. Trước khi mở Pull Request, đảm bảo các lệnh sau chạy thành công trên Python 3.12:
   ```bash
   ruff format --check .
   ruff check .
   pytest
   ```
5. Trong mô tả PR, ghi rõ:
   - Đã thay đổi gì và vì sao.
   - Cách kiểm tra.
   - Nguồn tham khảo hoặc công cụ AI đã hỗ trợ (nếu có).
6. Chỉ merge PR khi CI báo xanh và đã được review.