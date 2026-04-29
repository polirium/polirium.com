# Polirium Home Landing (Vue 3 + Vite)

Landing page giới thiệu Polirium ERP, được xây dựng bằng Vue 3 và Vite để dễ mở rộng tính năng về sau.

## Công nghệ sử dụng

- Vue 3
- Vite 5
- JSON i18n (Tiếng Việt / English)
- Static hosting friendly (deploy bằng thư mục `dist`)

## Tính năng hiện có

- Giao diện landing page giới thiệu Polirium ERP
- Nhận diện thương hiệu (logo + bảng màu)
- Chuyển ngôn ngữ VI/EN
- Lưu lựa chọn ngôn ngữ bằng `localStorage`
- SEO cơ bản: cập nhật `title` và `meta description` theo ngôn ngữ

## Cấu trúc thư mục

```text
polirium-home/
├─ public/
│  ├─ assets/
│  │  └─ polirium-logo.png
│  └─ locales/
│     ├─ vi.json
│     └─ en.json
├─ src/
│  ├─ App.vue
│  ├─ main.js
│  └─ style.css
├─ dist/
├─ index.html
├─ package.json
└─ vite.config.js
```

## Yêu cầu môi trường

- Node.js 18+
- npm 9+

## Cài đặt

```bash
npm install
```

## Chạy local (dev)

```bash
npm run dev
```

Sau khi chạy, mở URL Vite trả về trong terminal (thường là `http://localhost:5173`).

## Build production

```bash
npm run build
```

Kết quả build nằm trong thư mục `dist/`.

## Preview bản build local

```bash
npm run preview
```

## Deploy hosting

1. Build project: `npm run build`
2. Upload toàn bộ nội dung trong thư mục `dist/` lên thư mục web root của hosting.
3. Với SPA route, cấu hình web server fallback về `index.html`.

Ví dụ Nginx:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

## Tùy biến nội dung

- Chỉnh nội dung ngôn ngữ tại:
  - `public/locales/vi.json`
  - `public/locales/en.json`
- Chỉnh giao diện tại:
  - `src/style.css`
- Chỉnh bố cục và logic tại:
  - `src/App.vue`

## License

Dự án được phát hành theo giấy phép MIT. Xem file `LICENSE` để biết chi tiết.
