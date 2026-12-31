# Passdi – Hệ thống chợ thanh lý trực tuyến

Đồ án chuyên ngành, Khoa Công nghệ Thông tin, Trường Kỹ thuật và Công nghệ, Đại học Trà Vinh.

| | |
| --- | --- |
| Sinh viên | Phan Hoàng Dinh – lớp DA23TTA – MSSV 110123006 |
| Giảng viên hướng dẫn | ThS. Phạm Thị Trúc Mai |
| Email | phanhoangdinh106@gmail.com |
| Điện thoại | 0913082491 |
| Bản chạy thử | https://passdi.onrender.com (máy chủ miễn phí, lần mở đầu có thể chờ khoảng 1 phút) |

## 1. Giới thiệu

Passdi ("Không dùng nữa? Passdi!") là sàn mua bán đồ đã qua sử dụng giữa người với người (C2C), gồm ba giao diện: người mua, người bán và quản trị viên.

Chức năng chính:

- Mua ngay, thương lượng giá và đấu giá cập nhật thời gian thực qua WebSocket.
- Giỏ hàng nhiều gian hàng, đặt hàng thanh toán khi nhận hàng, trả hàng, đánh giá, tố cáo và chế tài gian hàng.
- Tin nhắn giữa người mua và người bán, thông báo tức thời, kho voucher, sản phẩm yêu thích.
- Trợ lý Passi tư vấn giá và gợi ý sản phẩm bằng Gemini API và kỹ thuật RAG.
- Dịch vụ tin đăng và gói gian hàng Mall thanh toán qua ZaloPay (môi trường thử nghiệm).
- Trang quản trị: người dùng, gian hàng, danh mục, tin đăng, đơn hàng, doanh thu dịch vụ và nội dung trang web.

## 2. Công nghệ

| Thành phần | Công nghệ |
| --- | --- |
| Giao diện | Vue 3, Vite, Bootstrap, Pinia, Chart.js |
| Máy chủ | Laravel 13 (REST API), Laravel Sanctum (xác thực), Laravel Reverb (WebSocket), bộ lập lịch Laravel |
| Cơ sở dữ liệu | MySQL (máy cá nhân), TiDB Cloud (bản chạy thử) |
| Dịch vụ ngoài | ZaloPay sandbox, Gemini API |
| Triển khai | Docker, Render |

## 3. Cấu trúc repository

| Thư mục | Nội dung |
| --- | --- |
| `setup/` | Hướng dẫn cài đặt, dữ liệu thử, sơ đồ triển khai |
| `src/backend/` | Mã nguồn API Laravel, migration, dữ liệu mẫu, kiểm thử |
| `src/frontend/` | Mã nguồn giao diện Vue |
| `progress-report/` | Báo cáo tiến độ hằng tuần |
| `thesis/` | Báo cáo đồ án: `doc`, `pdf`, `html`, `abs` (slide, poster), `refs` (tài liệu tham khảo) |
| `soft/` | Danh sách phần mềm sử dụng kèm đường dẫn tải |
| `docker/`, `docker-compose.yml`, `Dockerfile`, `deploy/` | Chạy bằng Docker và triển khai lên máy chủ |
| `docs/` | Tài liệu kỹ thuật và báo cáo kiểm chứng từng phần |
| `scripts/` | Tiện ích phát triển (mở đường hầm nhận callback ZaloPay) |
| `start-dev.ps1` | Mở bốn tiến trình phát triển bằng một lệnh trên Windows |

## 4. Kiến trúc

```text
Trình duyệt http://localhost:5173
  -> Vite (ứng dụng Vue; chuyển tiếp /api, /sanctum, /storage khi phát triển)
     -> Laravel http://127.0.0.1:8000
        -> MySQL 127.0.0.1:3306 / secondhand_marketplace
        -> src/backend/storage/app/public (tệp tải lên)
```

Trình duyệt gọi API cùng nguồn qua Vite, nên cookie đăng nhập (Sanctum, CSRF, SameSite=Lax) hoạt động mà không cần cookie khác miền.

## 5. Phần mềm cần có

- PHP **8.4.1 trở lên** (khuyên dùng PHP 8.4 của Laravel Herd; PHP 8.0 đi kèm XAMPP **không chạy được** backend này).
- Composer 2.
- Node.js 22.18+ (nhánh 22.x) hoặc 24.12+, kèm npm.
- MySQL: dùng MySQL của XAMPP hoặc bất kỳ máy chủ MySQL nào ở cổng 3306.

Chi tiết và đường dẫn tải: [`soft/README.md`](soft/README.md).

## 6. Cài đặt lần đầu

```powershell
git clone https://github.com/PHANHOANGDINH/cn-da23tta-phanhoangdinh-he-thong-cho-thanh-ly-truc-tuyen.git passdi
cd passdi

# Backend
cd src\backend
copy .env.example .env      # điền thông tin MySQL trên máy
composer install
php artisan key:generate
php artisan migrate
php artisan storage:link

# Frontend
cd ..\frontend
copy .env.example .env
npm install
```

Tạo trước cơ sở dữ liệu trống `secondhand_marketplace` trong MySQL (ví dụ bằng phpMyAdmin).

## 7. Chạy hệ thống

Cách nhanh trên Windows, chạy ở thư mục gốc:

```powershell
.\start-dev.ps1
```

Lệnh này mở bốn cửa sổ, tương ứng bốn tiến trình cần chạy song song (bật MySQL trước):

| # | Thư mục | Lệnh | Vai trò |
| --- | --- | --- | --- |
| 1 | `src/backend` | `php artisan serve --host=127.0.0.1 --port=8000` | API |
| 2 | `src/backend` | `php artisan reverb:start` | WebSocket cho đấu giá, thông báo, tin nhắn |
| 3 | `src/backend` | `php artisan schedule:work` | Mở/đóng phiên đấu giá, nhắc đơn hàng, gỡ chế tài hết hạn |
| 4 | `src/frontend` | `npm run dev` | Giao diện |

Mở http://localhost:5173.

Chạy bằng Docker (thay cho bốn cửa sổ): `docker compose up -d --build` (dừng bằng `docker compose down`). MySQL vẫn chạy trên máy, hai tệp `.env` được dùng lại.

## 8. Biến môi trường chính

| Biến | Giá trị trên máy / ý nghĩa |
| --- | --- |
| `APP_ENV` / `APP_URL` | `local` / `http://127.0.0.1:8000` |
| `APP_KEY` | Tạo một lần bằng `php artisan key:generate`, giữ nguyên về sau |
| `DB_HOST` / `DB_PORT` / `DB_DATABASE` | `127.0.0.1` / `3306` / `secondhand_marketplace` |
| `DB_USERNAME` / `DB_PASSWORD` | Tài khoản MySQL trên máy |
| `FRONTEND_URLS` / `SANCTUM_STATEFUL_DOMAINS` | `http://localhost:5173` / `localhost:5173` |
| `REVERB_APP_ID` / `REVERB_APP_KEY` / `REVERB_APP_SECRET` | Khóa WebSocket; frontend chỉ dùng `VITE_REVERB_APP_KEY` |
| `GEMINI_API_KEY` | Khóa Gemini cho trợ lý Passi |
| `ZALOPAY_APP_ID` / `ZALOPAY_KEY1` / `ZALOPAY_KEY2` | Khóa ZaloPay sandbox, chỉ đặt ở backend |
| `MAIL_MAILER` | `log`: thư đặt lại mật khẩu ghi vào `src/backend/storage/logs/laravel.log` |

Các khóa bí mật chỉ đặt trong tệp `.env` trên máy hoặc trong trang cài đặt của Render, không đưa lên repository. Sau khi sửa `.env` của backend, chạy `php artisan config:clear` rồi khởi động lại.

## 9. Dữ liệu thử

Đặt `DEMO_PASSWORD` (ít nhất 12 ký tự) trong `src/backend/.env`, rồi chạy:

```powershell
cd src\backend
php artisan config:clear
php artisan db:seed --class=FinalDemoSeeder --no-interaction
```

Lệnh này tạo tài khoản quản trị viên, người bán, người mua, gian hàng, tin đăng, phiên đấu giá, đơn hàng, đánh giá và tin nhắn mẫu. Dữ liệu cũ được giữ nguyên, chạy lại nhiều lần không làm mất dữ liệu.

## 10. Tài khoản dùng thử trên bản chạy thử

| Vai trò | Email |
| --- | --- |
| Quản trị viên | `admin@passlai.local` |
| Người bán (gian hàng "Góc Táo Cũ") | `nguyen.minh.anh@passlai.local` |
| Người mua | `mua.tam@demo.passdi.local` |

Mật khẩu được cung cấp khi bảo vệ đồ án.

## 11. Kiểm thử

Kiểm thử backend dùng cơ sở dữ liệu riêng `secondhand_marketplace_test`, không chạy trên cơ sở dữ liệu phát triển.

```powershell
cd src\backend
php artisan test --compact
php vendor/bin/pint --dirty

cd ..\frontend
npm run test:unit -- --run
npm run lint
npm run build
```

## 12. Hạn chế

- ZaloPay mới chạy ở môi trường thử nghiệm và chỉ dùng để thanh toán dịch vụ tin đăng; đơn hàng thanh toán khi nhận hàng.
- Chưa kết nối đơn vị vận chuyển; phí và trạng thái giao hàng do người bán tự cập nhật.
- Bản chạy thử dùng gói máy chủ miễn phí nên tạm ngừng khi lâu không có truy cập.
- Muốn nhận callback ZaloPay trên máy cá nhân cần mở đường hầm HTTPS (`scripts/zalopay-tunnel.ps1`).

## 13. Tài liệu thêm

- Báo cáo đồ án: [`thesis/pdf/BaoCao_DoAn_Passdi.pdf`](thesis/pdf/BaoCao_DoAn_Passdi.pdf)
- Hướng dẫn cài đặt và sơ đồ triển khai: [`setup/README.md`](setup/README.md)
- Báo cáo tiến độ: [`progress-report/`](progress-report/README.md)
- Tài liệu API và nghiệp vụ: [`docs/api-summary.md`](docs/api-summary.md), [`docs/business-rules.md`](docs/business-rules.md)
