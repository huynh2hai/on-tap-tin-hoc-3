# Ôn tập Tin học 3 – Cuối học kì I

Website ôn tập và kiểm tra 20 câu hỏi. Toàn bộ chỉ nằm trong **một file `index.html`**: không cần cài đặt, không cần build, không cần Internet sau khi đã tải trang.

- `index.html`: website
- `dap-an.md`: danh sách câu hỏi, đáp án và kết quả rà soát

## Chạy ở máy tính (local)

Cách nhanh nhất: **nháy đúp vào `index.html`** để mở bằng Chrome/Safari.

Hoặc chạy server để mở từ iPad cùng mạng Wi-Fi:

```bash
cd "/Users/theone/Sites/on tap tin hoc 3"
python3 -m http.server 8080
```

- Trên máy tính: mở http://localhost:8080
- Trên iPad (cùng Wi-Fi): mở `http://<IP-của-Mac>:8080`. Xem IP bằng lệnh `ipconfig getifaddr en0`.

## Deploy miễn phí (chọn 1 cách)

### Cách 1: Netlify Drop (dễ nhất, không cần Git)
1. Vào https://app.netlify.com/drop và đăng nhập (miễn phí).
2. Kéo thả **cả thư mục** này vào trang.
3. Nhận link dạng `https://ten-ngau-nhien.netlify.app`. Có thể đổi tên trong *Site settings*.

### Cách 2: GitHub Pages
```bash
cd "/Users/theone/Sites/on tap tin hoc 3"
git init && git add index.html README.md dap-an.md
git commit -m "Ôn tập Tin học 3"
gh repo create on-tap-tin-hoc-3 --public --source=. --push
gh api -X POST repos/{owner}/on-tap-tin-hoc-3/pages -f "source[branch]=main" -f "source[path]=/"
```
Link: `https://<tên-github>.github.io/on-tap-tin-hoc-3/` (đợi 1–2 phút).

### Cách 3: Vercel / Cloudflare Pages
- Vercel: `npx vercel --prod` trong thư mục này.
- Cloudflare Pages: *Create project → Direct upload*, rồi kéo thả thư mục.

## Mẹo cho iPad
Mở link bằng Safari → nút Chia sẻ → **Thêm vào MH chính**. Trang sẽ có biểu tượng như một ứng dụng.
