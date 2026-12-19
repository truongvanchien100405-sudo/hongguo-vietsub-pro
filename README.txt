HONGGUO PRO – TV CHIẾN TD

Bản giao diện được thiết kế lại theo phong cách cinematic premium, responsive cho iPhone và máy tính.

Cách dùng: tải index.html lên GitHub Pages (đặt ở thư mục gốc repository).

Lưu ý: giao diện frontend chưa tự có dữ liệu phim hoặc xử lý video. Cần backend tương thích và cấu hình API_BASE ở đầu thẻ script để dùng tìm phim, top phim, danh sách tập, tải tập và VietSub. Chỉ tải/xử lý nội dung bạn có quyền sử dụng.


ACCOUNT FEATURE:
- Local registration, login, logout, and automatic login restoration on the same browser.
- Passwords are not stored as plain text; the demo stores a salted PBKDF2 hash in browser localStorage.
- This is a local demo account system only. Accounts do not sync across devices/browsers and may be cleared if browser data is erased.
- For real public accounts, use a backend authentication service with HTTPS, server-side password hashing, database storage, and secure session cookies. Do not treat localStorage authentication as production security.
