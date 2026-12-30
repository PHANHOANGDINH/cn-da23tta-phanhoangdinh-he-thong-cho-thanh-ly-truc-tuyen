# Hướng dẫn cài đặt Passdi

## 1. Phần mềm cần có

Xem danh sách và đường dẫn tải ở [`soft/README.md`](../soft/README.md): PHP 8.4, Composer 2, Node.js 22.18+ hoặc 24.12+, MySQL (XAMPP), Git.

## 2. Cài đặt trên máy (Windows)

```powershell
git clone https://github.com/PHANHOANGDINH/cn-da23tta-phanhoangdinh-he-thong-cho-thanh-ly-truc-tuyen.git passdi
cd passdi

# Backend (Laravel)
cd src\backend
copy .env.example .env          # sửa DB_DATABASE, DB_USERNAME, DB_PASSWORD cho MySQL trên máy
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed --class=FinalDemoSeeder --no-interaction   # dữ liệu thử dùng trong báo cáo
php artisan storage:link

# Frontend (Vue)
cd ..\frontend
copy .env.example .env
npm install
```

Tạo trước cơ sở dữ liệu trống `secondhand_marketplace` trong MySQL (phpMyAdmin của XAMPP).

## 3. Chạy hệ thống

Từ thư mục gốc, chạy `.\start-dev.ps1`. Lệnh này mở bốn cửa sổ:

| Tiến trình | Thư mục | Lệnh |
| --- | --- | --- |
| API | `src/backend` | `php artisan serve --host=127.0.0.1 --port=8000` |
| WebSocket | `src/backend` | `php artisan reverb:start` |
| Bộ lập lịch | `src/backend` | `php artisan schedule:work` |
| Giao diện | `src/frontend` | `npm run dev` |

Mở http://localhost:5173.

Cách khác: chạy bằng Docker với `docker compose up` (xem `docker-compose.yml` và thư mục `docker/`).

## 4. Dữ liệu thử

`src/backend/database/seeders/FinalDemoSeeder.php` tạo tài khoản, gian hàng, tin đăng, đơn hàng, phiên đấu giá dùng để chụp các hình trong báo cáo (Chương 4).

## 5. Sơ đồ triển khai

```text
Trình duyệt
   │ HTTPS
   ▼
Render (Docker, 1 container) ── https://passdi.onrender.com
   ├─ nginx: phục vụ giao diện Vue đã build, chuyển /api đến PHP-FPM
   ├─ PHP-FPM: Laravel REST API
   ├─ Reverb: WebSocket (đấu giá, thông báo, tin nhắn)
   └─ Scheduler: đóng phiên đấu giá, nhắc đơn hàng
   │
   ├──► TiDB Cloud (MySQL tương thích)
   ├──► Gemini API (trợ lý Passi)
   └──► ZaloPay sandbox (thanh toán dịch vụ tin đăng)
```

Tệp triển khai: `Dockerfile`, thư mục `deploy/` (cấu hình nginx, PHP-FPM, supervisord). Biến môi trường đặt trong trang cài đặt của Render, không lưu trong repository.
