# Frontend Vue – chạy trên máy

Vue 3, Vite, Bootstrap, Pinia, Chart.js. Xem phần cài đặt đầy đủ ở [README gốc](../../README.md).

```powershell
npm install
# Lần đầu: chép .env.example thành .env
npm run dev
```

- Mở http://localhost:5173 sau khi backend đã chạy ở http://127.0.0.1:8000.
- Giữ `VITE_API_BASE_URL=/` và `VITE_BACKEND_PROXY_TARGET=http://127.0.0.1:8000`; Vite chuyển tiếp các yêu cầu API để cookie đăng nhập hoạt động.
- Khởi động lại Vite sau khi sửa `.env`.

```powershell
npm run test:unit -- --run
npm run lint
npm run build
```

`npm run build` tạo bản giao diện tĩnh trong `dist/`.
