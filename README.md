# Endless LIBRAry - October Project for Thỏ (Da LAB)

Dự án clone 100% giao diện website: [https://endlesslibrary.netlify.app/](https://endlesslibrary.netlify.app/)
Thực hiện bởi Vòng Tròn Nhỏ.

## Cấu trúc thư mục

```
e:\Work\IDOL\
├── index.html          # File HTML hoàn chỉnh (chứa toàn bộ UI, layout, CSS, script hiệu ứng, audio API, Sheet API)
├── favicon.ico         # Favicon icon
├── TYPO.png            # Banner / Typography chính của Endless LIBRAry
├── logo-vtn.png        # Logo Vòng Tròn Nhỏ
├── background.webp     # Ảnh nền không gian ma mị / huyền ảo
├── book.webp           # Cuốn sách ma thuật trung tâm
├── fairy-dust.webp     # Bụi tiên / hiệu ứng ánh sáng
├── paper-1.webp        # Texture giấy cổ 1
├── paper-2.webp        # Texture giấy cổ 2
├── paper-3.webp        # Texture giấy cổ 3
└── README.md           # Tài liệu hướng dẫn
```

## Các tính năng & Hiệu ứng đã sao chép nguyên bản 100%

1. **Hiệu ứng & Phong cách đồ họa:**
   - Gam màu tím huyền bí, chữ nhũ vàng (`--gold-bright: #f3e2ab`, `--gold: #d8b877`, `--purple-deep: #1c0f3d`).
   - Phông chữ sang trọng cổ điển: `Cormorant Garamond` & `Be Vietnam Pro` từ Google Fonts.
   - Canvas hạt ánh sáng bay lơ lửng (ambient sparkles).
   - Cuốn sách phép thuật mở ra với hiệu ứng giấy cổ texture.

2. **Hệ thống Tabs điều hướng (mượt mà, tự động chuyển dropdown trên Mobile):**
   - **Về dự án / Story:** Giới thiệu bối cảnh, thông điệp "Endless LIBRAry".
   - **Tiến độ gây quỹ (Progress):** Cột mốc và thanh đo tiến độ đặc trưng.
   - **Nhật ký kiến tạo (Project Progress):** Đồng bộ tự động theo thời gian thực từ Google Sheets.
   - **Lịch sự kiện (Event Schedule):** Tự động tải từ Google Sheets + nút tạo lịch Google Calendar.
   - **Memories:** Thư viện ảnh ký ức lưu trữ trên Google Drive, tích hợp xem ảnh phóng to (lightbox modal).
   - **Các gói quà (Fund Cards):** Chi tiết các mốc ủng hộ và phần quà tương ứng.
   - **Đóng góp (Donate):** Thông tin chuyển khoản, mã QR, hướng dẫn nội dung chuyển khoản.
   - **Bức tường tri ân (Thank You Wall):** Danh sách người ủng hộ qua Apps Script API.
   - **Tra cứu đóng góp (Lookup):** Tra cứu thông tin ủng hộ.

3. **Âm nhạc nền (Background Music):**
   - Tích hợp YouTube IFrame API tự động phát bản nhạc chủ đề (start từ giây 14 đến 2'35 rồi lặp lại).
   - Nút bật/tắt nhạc cố định góc dưới bên phải với hiệu ứng equalizer sóng nhạc động.

## Hướng dẫn xem & chạy thử cục bộ (Local)

### Cách 1: Sử dụng Python HTTP Server
Mở terminal tại thư mục này và chạy:
```bash
python -m http.server 8000
```
Sau đó mở trình duyệt truy cập: [http://localhost:8000/](http://localhost:8000/)

### Cách 2: Sử dụng tiện ích Live Server trong VS Code
Nhấp chuột phải vào `index.html` và chọn **Open with Live Server**.

### Cách 3: Sử dụng Node.js (npx serve)
```bash
npx serve .
```

## Hướng dẫn Deploy lên mạng (Netlify, Vercel, GitHub Pages)
Vì toàn bộ dự án là static website tiêu chuẩn (HTML5, CSS3, ES6 JavaScript):
- **Netlify:** Kéo thả toàn bộ thư mục `IDOL` vào [Netlify Drop](https://app.netlify.com/drop) là có ngay link online.
- **GitHub Pages:** Đẩy toàn bộ source code lên repo GitHub, vào Settings > Pages > chọn nhánh `main` / root folder.
- **Vercel:** Chạy `npx vercel` hoặc kết nối qua GitHub.
