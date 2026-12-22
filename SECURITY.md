# Chính sách bảo mật (Security Policy)

## Phiên bản được hỗ trợ
| Phiên bản | Hỗ trợ bảo mật |
| --------- | -------------- |
| `main` (đang phát triển) | Có |

## Báo cáo lỗ hổng bảo mật
Nếu bạn phát hiện lỗ hổng bảo mật trong dự án (ví dụ: lộ khóa bí mật, lỗi xác thực API, lỗi CSRF, SQL injection...), **vui lòng không đăng công khai trong Issue công khai**.

Thay vào đó, hãy liên hệ trực tiếp với người duy trì dự án qua tính năng **Private Vulnerability Reporting** (tab *Security* trên GitHub) hoặc qua email liên hệ học phần.

## Nguyên tắc bảo mật của dự án
- Không commit tệp `.env`, cơ sở dữ liệu `.db`, `SECRET_KEY` hoặc token API lên Git.
- Các biểu mẫu web sử dụng bảo vệ CSRF.
- Các endpoint REST API sử dụng xác thực bằng token qua biến môi trường.