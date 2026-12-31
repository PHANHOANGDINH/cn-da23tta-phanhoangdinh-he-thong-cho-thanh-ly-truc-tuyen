# Backend Laravel – chạy trên máy

Xem phần cài đặt đầy đủ ở [README gốc](../../README.md) và [`setup/README.md`](../../setup/README.md).

```powershell
composer install
# Lần đầu: chép .env.example thành .env và điền thông tin MySQL trên máy
php artisan key:generate      # chỉ khi APP_KEY còn trống
php artisan config:clear
php artisan migrate
php artisan storage:link
php artisan serve --host=127.0.0.1 --port=8000
```

- Cần PHP 8.4.1 trở lên. Cơ sở dữ liệu mặc định: MySQL tại 127.0.0.1:3306, tên `secondhand_marketplace`.
- Không xóa hay tạo lại cơ sở dữ liệu đang có dữ liệu.
- `./serve.ps1` chạy máy chủ với giới hạn tải tệp của dự án.
- Thư đặt lại mật khẩu mặc định ghi vào `storage/logs/laravel.log`.
- Kiểm thử dùng cơ sở dữ liệu riêng `secondhand_marketplace_test` (xem `.env.testing.example`): `php artisan test --compact`; định dạng mã: `php vendor/bin/pint --dirty`.
