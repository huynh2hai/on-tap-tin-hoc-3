# CLAUDE.md – Hướng dẫn cho session sau

Website ôn tập và kiểm tra **Tin học lớp 3, cuối học kì I (năm học 2026–2027)** cho học sinh tiểu học. Học sinh dùng trên máy tính và iPad. Toàn bộ giao diện và nội dung bằng **tiếng Việt**.

- **Trang công khai:** https://huynh2hai.github.io/on-tap-tin-hoc-3/
- **Repo:** https://github.com/huynh2hai/on-tap-tin-hoc-3 (public, nhánh `main`)
- **Deploy:** GitHub Pages lấy trực tiếp từ `main` / thư mục gốc. Không có build hay CI. Cứ `git push` là khoảng 1 phút sau trang được cập nhật.

## Cấu trúc

| File | Vai trò |
|---|---|
| `index.html` | **Toàn bộ ứng dụng**: HTML, CSS và JS thuần trong một file, không thư viện, không build. Phải giữ nguyên dạng một file, mở trực tiếp bằng `file://` vẫn chạy được. |
| `dap-an.md` | Danh sách 20 câu chép từ đề cương giấy, kèm kết quả rà soát đáp án. |
| `README.md` | Hướng dẫn cho người dùng: chạy local và deploy. |
| `*.HEIC` | Ảnh gốc của đề cương, có chữ viết tay của học sinh. **Bị `.gitignore`, không được đưa lên repo.** |

## Nguồn nội dung và quyết định về đáp án

Nguồn là 2 ảnh chụp đề cương (IMG_6378, IMG_6379), gồm 20 câu thuộc 7 chủ đề. Khi sửa câu hỏi, cập nhật **cả `index.html` và `dap-an.md`**.

- **Câu 13: đề cương in đáp án SAI.** Đề hỏi "hai ngón cái đặt trên phím nào" nhưng ghi đáp án "phím F và J".
  - Website dạy đáp án đúng là **phím cách (Space)**. Field `note` của câu này giải thích điểm khác biệt so với đề cương.
  - Nếu cô giáo xác nhận đề định hỏi "ngón trỏ", hãy sửa cả `text` lẫn `check` của câu 13.
- Câu 2: đề in thiếu phương án B. Web đánh lại nhãn A/B/C.
- Câu 8 và 15 là tự luận. Để tự chấm được, web đổi hình thức:
  - Câu 8: chọn 2 bộ phận khác nhau cùng công dụng tương ứng (dùng `<select>`).
  - Câu 15: chọn tất cả các đáp án đúng, có đáp án nhiễu.

## Mô hình dữ liệu (trong `<script>` của `index.html`)

- `TOPICS`: mảng 7 tên chủ đề. `q.t` là chỉ số trong mảng này.
- `Q`: mảng câu hỏi `{ id, t, type, text, exp, note?, hint? }` cùng các trường riêng theo loại:
  - `mc`: `opts[]` và `ans` (chỉ số đáp án đúng theo thứ tự **gốc**).
  - `text`: `answer` (chuỗi hiển thị), `check(s)` (nhận chuỗi đã `norm()`: chữ thường, bỏ dấu, đ→d), `inputmode?`.
  - `multi`: `opts[]` và `ans[]` (các chỉ số đúng).
  - `match`: dùng `PARTS` (key → `{name, use}`) và `USE_ORDER`. Đáp án lưu dạng `[{p, u}, {p, u}]`; đúng khi `u === p` và hai `p` khác nhau.
- Thêm loại câu mới thì cập nhật đủ: `isAnswered`, `isCorrect`, `correctText`, `renderBody`.
- Ở chế độ kiểm tra, khi đảo đáp án thì chỉ đảo **thứ tự hiển thị** qua `S.perms[id]`. Câu trả lời luôn lưu bằng chỉ số gốc.

## Luồng màn hình

Biến `S` giữ trạng thái màn hình hiện tại (`S.screen`). Các màn hình:

1. `home()`
2. `startStudy(ids?)` / `renderStudy()`: Ôn tập, có phản hồi ngay.
3. `startTest(shuffle)` / `renderTest()` → `askSubmit()` → `showResult()`
4. `showStats()`

- `renderBody(q, el, {store, perm, locked, reveal, onChange, onEnter})` dùng chung cho ôn tập, kiểm tra và xem lại kết quả.
- Hộp xác nhận dùng `confirmModal(html, yesText, onYes, noText)`. **Không dùng `alert`/`confirm`.**

## localStorage (lưu riêng trên từng thiết bị và trình duyệt)

| Key | Nội dung |
|---|---|
| `th3-name` | Tên học sinh (không bắt buộc). |
| `th3-shuf` | `"0"` = tắt đảo câu; mặc định là bật. |
| `th3-best` | `{score, name, date}`: điểm cao nhất (thang 10). |
| `th3-stats` | `{attempts: [{at, right, total, mins, name}], perQ: {id: {done, wrong}}}`. |

- Chỉ bài **kiểm tra đã nộp** mới được ghi vào `th3-stats`, thông qua `recordStats()` gọi trong `showResult()`.
- `perQ` dùng `id` gốc của câu hỏi. **Nếu đổi `id` hoặc thứ tự câu thì thống kê cũ sẽ bị lệch.** Nên thêm câu mới với `id` mới thay vì đánh số lại.
- Giữ tương thích ngược với dữ liệu đã lưu. Nếu đổi cấu trúc thì viết migrate trong `loadStats()`.

## Chạy và kiểm tra

```bash
cd "/Users/theone/Sites/on tap tin hoc 3"
python3 -m http.server 8080      # http://localhost:8080
```

- Có thể kiểm tra nhanh logic chấm bằng cách gọi `isCorrect(byId(id), answer)` trong console của trình duyệt.
- Các hàm và biến ở top-level đều truy cập được từ console: `startTest`, `showResult`, `showStats`, `S`.
- Sau khi sửa, kiểm tra cả khung hẹp (iPad hoặc điện thoại), vì có `@media` ở 480/560/600px.

## Quy ước

- Học sinh lớp 3: chữ to (≥18px), nút ≥52px, ô nhập ≥16px để iOS không tự phóng to. Câu chữ ngắn gọn, thân thiện, có emoji vừa phải.
- Không thêm dependency hay bước build. Không gửi dữ liệu ra ngoài, vì trang chỉ chạy tĩnh và không cần backend.
- Commit thì kết thúc message bằng dòng `Co-Authored-By` như các commit trước.
