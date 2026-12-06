# 🛒 FastCart POS - Hệ Thống Quản Lý Bán Lẻ & Kho Hàng Thông Minh

FastCart POS là giải pháp quản lý bán hàng và kho hàng đa nền tảng cho cửa hàng tạp hóa, siêu thị mini và đại lý bán sỉ/lẻ. Hệ thống hỗ trợ đầy đủ giao diện Sáng / Tối (Light & Dark Mode), quét mã vạch qua Camera WebRTC hoặc máy quét vật lý, thanh toán VietQR động, quy cách đóng gói đa cấp (Multi-UoM), quản lý lô hạn sử dụng FEFO và sổ công nợ 2 chiều.

---

## 🌐 Bản Triển Khai Online (Cloud)

- **Frontend (Vercel):** https://fast-cart-pos.vercel.app/
- **Backend API (Render):** https://fastcart-pos-api.onrender.com (`/health` kiểm tra trạng thái)
- **Cơ sở dữ liệu:** PostgreSQL trên Neon
- **Tài khoản dùng thử mẫu:** `ThuyLam@gmail.com` / `123456` *(đã nạp sẵn ~100 mặt hàng tạp hóa với mã vạch EAN-13 thật)*

> **Lưu ý:** Backend chạy trên gói miễn phí Render, nếu không có truy cập trong 15 phút máy chủ sẽ tạm ngủ và cần khoảng **30–50 giây** cho lần kết nối đầu tiên.

---

## ✨ Tính Năng Nổi Bật

### 1. Quầy Thu Ngân (POS) & Giữ Đơn
- Tìm kiếm nhanh bằng tên, SKU hoặc quét mã vạch (**Camera WebRTC** trực tiếp trên điện thoại/laptop qua `html5-qrcode` hoặc máy quét USB/Bluetooth).
- Phím tắt thao tác nhanh (`F2` tìm kiếm, `F9` thanh toán), hỗ trợ **giữ nhiều đơn hàng tạm** song song.
- Hỗ trợ bán theo nhiều đơn vị tính (Lẻ / Dây / Lốc / Thùng), tự động áp dụng **giá bán sỉ (`WHOLESALE`)** hoặc **giá bán lẻ** theo loại khách hàng.
- Gợi ý tiền khách đưa, tính tiền thừa, tạo mã thanh toán **VietQR động** chuẩn Napas247, in hóa đơn nhiệt (`58mm` / `80mm` / `A4`) và **Phiếu Giao Hàng A4/A5** cho đại lý.
- Cho phép hủy hóa đơn kèm lý do và tự động hoàn tồn kho / công nợ.

### 2. Quản Lý Sản Phẩm, Quy Cách Đa Cấp (Multi-UoM) & Tem Nhãn
- Quản lý mã SKU, mã vạch EAN-13, giá nhập, giá bán lẻ, giá bán sỉ, tồn kho tối thiểu và cảnh báo sắp hết hàng.
- Hỗ trợ **đơn vị quy đổi đa cấp** (`ProductUnit`) kèm hệ số quy đổi và mã vạch riêng cho từng quy cách (VD: quét mã thùng tự nhận đúng giá thùng và trừ tồn theo đơn vị cơ sở).
- **Quét mã thêm/sửa nhanh sản phẩm** trực tiếp bằng camera (`Quét mã thêm SP`, `Lưu & Quét tiếp`).
- **In tem nhãn mã vạch** hàng loạt theo khổ giấy **A4** (3 cột) hoặc máy in decal cuộn **`50×30mm`** (`JsBarcode`).
- Nhập & xuất danh sách hàng hóa qua file **Excel (`.xlsx`)** bằng SheetJS.

### 3. Kho Hàng, Lô & Hạn Sử Dụng (FEFO)
- Theo dõi lô sản xuất, ngày sản xuất và hạn sử dụng (`ProductBatch`).
- Tự động trừ tồn kho theo nguyên tắc **FEFO (First Expired, First Out — cận hạn xuất trước)** khi bán hàng.
- Cảnh báo mặt hàng sắp hết hạn (`<= 7` / `<= 30` ngày) và đã quá hạn; hỗ trợ kiểm kê điều chỉnh tồn (`ADJUST`) và tra cứu lịch sử xuất/nhập/điều chỉnh kho.

### 4. Kệ Hàng & Định Vị Vị Trí
- Phân nhóm sản phẩm theo danh mục và gắn vị trí kệ lưu trữ (VD: *Kệ A - Mì*, *Kệ B - Dầu ăn & Gia vị*).
- Hiển thị nhãn vị trí kệ ngay trên thẻ sản phẩm tại quầy POS giúp nhân viên lấy hàng nhanh.

### 5. Bán Sỉ B2B, Đối Tác & Sổ Công Nợ 2 Chiều
- Quản lý khách hàng **Bán lẻ (`RETAIL`)** và **Đại lý / Bán sỉ (`WHOLESALE`)** kèm hạn mức công nợ (`debtLimit`), lịch sử mua hàng và phiếu thu nợ (`PT...`).
- Quản lý nhà cung cấp, tạo phiếu nhập kho theo đơn vị quy đổi & số lô/HSD (`PN...`), ghi nhận và thanh toán công nợ nhà cung cấp (`PC...`).

### 6. Báo Cáo & Thống Kê
- Tổng hợp doanh thu, giá vốn (COGS), lợi nhuận gộp, số đơn thành công/đã hủy và công nợ.
- Biểu đồ trực quan theo ngày/tháng (`Recharts`), xếp hạng sản phẩm bán chạy nhất và danh sách hàng cần nhập thêm.

---

## 🛠️ Công Nghệ & Cấu Trúc Dự Án

- **Frontend (`frontend/`):** React `^19.2`, Vite `^8.3`, Tailwind CSS `^4.3`, React Router DOM `^7.18`, Axios, Lucide React, Recharts, `html5-qrcode`, `JsBarcode`, SheetJS (`xlsx`), `@vitejs/plugin-basic-ssl`.
- **Backend (`backend/`):** Node.js (`>=20`), Express `^5.2`, Sequelize `^6.37` + `sequelize-cli`, PostgreSQL (`pg`), JWT, `bcryptjs`, `helmet`, `cors`, `express-rate-limit`, `morgan`.

```text
FastCart-POS/
├── backend/              # API Express 5, Models, Migrations, Controllers, Routes
├── frontend/             # Ứng dụng React SPA (Vite + Tailwind CSS v4)
├── .github/workflows/    # CI Quality Gate (kiểm tra cú pháp backend & build frontend)
├── DEPLOY.md             # Hướng dẫn triển khai Neon + Render + Vercel chi tiết
├── render.yaml           # Cấu hình Blueprint triển khai Backend trên Render
├── package.json          # Script tiện ích ở thư mục gốc
└── start.bat             # Script khởi chạy nhanh Backend + Frontend trên Windows
```

---

## 🚀 Hướng Dẫn Cài Đặt & Khởi Chạy Local

### 1. Yêu cầu môi trường
- **Node.js** phiên bản **20+**
- **PostgreSQL** phiên bản **14+** (chạy cục bộ)

### 2. Cài đặt thư viện
Từ thư mục gốc của dự án, chạy:

```bash
npm run install:all
```

*(Hoặc chạy riêng `npm install` bên trong từng thư mục `backend/` và `frontend/`.)*

### 3. Cấu hình biến môi trường & Cơ sở dữ liệu
Tạo file `backend/.env` từ mẫu [backend/.env.example](backend/.env.example) với thông số PostgreSQL cục bộ:

```env
PORT=5000
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_NAME=dailybanle_dev
DB_HOST=127.0.0.1
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=7d
```

> **Lưu ý về Frontend khi chạy Local:** Không cần tạo `frontend/.env` (hoặc để trống `VITE_API_URL` theo [frontend/.env.example](frontend/.env.example)) để Vite tự proxy đường dẫn `/api` sang `http://localhost:5000`, tránh lỗi Mixed Content vì giao diện chạy qua HTTPS cục bộ (`@vitejs/plugin-basic-ssl`).

Tạo database `dailybanle_dev` trong PostgreSQL (nếu chưa có) rồi chạy migration:

```bash
cd backend
npx sequelize-cli db:migrate
```

### 4. Khởi chạy ứng dụng
- **Cách 1 (Khuyên dùng trên Windows):** Nhấp đúp file `start.bat` ở thư mục gốc.
- **Cách 2 (Chạy bằng terminal):**
  ```bash
  # Terminal 1 - Backend (cổng 5000):
  npm run dev:backend

  # Terminal 2 - Frontend (HTTPS cổng 5173):
  npm run dev:frontend
  ```

Truy cập ứng dụng cục bộ tại: **`https://localhost:5173`** *(chấp nhận chứng chỉ tự ký trên trình duyệt để kích hoạt Camera WebRTC quét mã vạch)*.

---

## ☁️ Triển Khai Production (Vercel + Render + Neon)

Xem hướng dẫn cấu hình từng bước (Neon Direct URL, Render Blueprint `render.yaml`, biến `VITE_API_URL` trên Vercel và `CORS_ORIGIN` trên Render) trong tài liệu [DEPLOY.md](DEPLOY.md).

---

## 📄 Bản Quyền
Dự án được xây dựng và phát triển phục vụ khóa luận tốt nghiệp và chuyển đổi số quy trình bán lẻ tại cửa hàng.
