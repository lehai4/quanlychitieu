# Quản lý chi tiêu (PWA)

Web app ghi chép thu chi, có biểu đồ và ngân sách tháng. Cài được ra màn hình chính điện thoại hoặc máy tính, và chạy được khi không có mạng.

## Cấu trúc

```
index.html             toàn bộ app (giao diện + code)
manifest.webmanifest   tên, màu, icon để cài app
sw.js                  service worker: lưu app để chạy offline
icons/                 icon các cỡ
```

## Đưa lên web

PWA chỉ cài được khi trang chạy trên **HTTPS**. Các dịch vụ dưới đây đều miễn phí và tự có HTTPS. Upload **cả thư mục** (không chỉ file `index.html`).

### Cách 0: GitHub + Vercel (đang dùng)
1. Đẩy thư mục này lên một repo GitHub.
2. Trên Vercel chọn *Add New → Project*, import repo đó, rồi cấu hình:
   - **Framework Preset**: `Other`
   - **Build Command** và **Output Directory**: để trống (đây là trang tĩnh, không cần build)
   - **Root Directory**: nếu app nằm trong thư mục con của repo (ví dụ `quan-ly-chi-tieu/`), chọn đúng thư mục đó
3. Bấm *Deploy*. Từ đó, mỗi lần push lên GitHub, Vercel sẽ tự cập nhật. Nhớ tăng `VERSION` trong `sw.js` khi sửa app.

### Cách 1: Netlify Drop (nhanh nhất, kéo thả)
1. Vào https://app.netlify.com/drop và đăng nhập (có thể dùng tài khoản GitHub hoặc Google).
2. Kéo **cả thư mục `quan-ly-chi-tieu`** thả vào trang.
3. Nhận link dạng `https://ten-ngau-nhien.netlify.app`. Có thể đổi tên trong *Site configuration → Change site name*.

### Cách 2: GitHub Pages
1. Tạo repo mới trên GitHub, ví dụ `chi-tieu`.
2. Bấm *Add file → Upload files* và kéo toàn bộ file, kèm thư mục `icons`, vào rồi *Commit*.
3. Vào *Settings → Pages*, mục *Branch* chọn `main` / `(root)`, bấm *Save*.
4. Sau 1–2 phút, app có ở `https://<tên-github>.github.io/chi-tieu/`.

## Cài về máy

| Thiết bị | Cách cài |
|---|---|
| Android (Chrome) | Bấm nút **📲 Cài app** trên trang, hoặc menu ⋮ → *Cài đặt ứng dụng* / *Thêm vào màn hình chính* |
| iPhone / iPad | Mở bằng **Safari** → nút Chia sẻ ↑ → *Thêm vào MH chính* (bấm nút 📲 trên trang để xem hướng dẫn) |
| Máy tính (Chrome/Edge) | Bấm nút **📲 Cài app** hoặc biểu tượng cài đặt ở cuối thanh địa chỉ |

## Lưu ý về dữ liệu

- Dữ liệu lưu **trên từng thiết bị**, không đồng bộ: khoản nhập trên điện thoại sẽ không hiện trên máy tính. Muốn chuyển dữ liệu thì bấm **Sao lưu** ở máy này rồi **Khôi phục** ở máy kia.
- Không có máy chủ nào lưu dữ liệu của bạn: link web chỉ chứa phần app, ai mở link cũng chỉ thấy dữ liệu của chính họ.
- Nếu gỡ app hoặc xoá dữ liệu trình duyệt thì dữ liệu sẽ mất. Hãy thỉnh thoảng bấm **Sao lưu**.

## Khi sửa app

Sau mỗi lần sửa, mở `sw.js` và tăng `VERSION` (ví dụ `"v1"` → `"v2"`) rồi upload lại. Máy đã cài sẽ nhận bản mới ở lần mở app tiếp theo.
