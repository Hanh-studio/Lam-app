# Lam – trang web

Trang giới thiệu app nghe truyện **Lam** của hanh-studio: trang chủ, Quyền riêng tư, Điều khoản, Hỗ trợ.
Web tĩnh (HTML + CSS, một đoạn JavaScript nhỏ cho băng chuyền truyện), không cần cài gì, mở `index.html` là xem được.

## Các file

```
index.html      Trang chủ
privacy.html    Chính sách quyền riêng tư (Google Play / App Store yêu cầu)
terms.html      Điều khoản sử dụng
support.html    Hỗ trợ, câu hỏi thường gặp, cách xoá dữ liệu
style.css       Màu, chữ, bố cục (tự đổi bố cục từ 860px trở lên cho máy tính)
covers/         Bìa truyện, ảnh màn hình app, icon
.nojekyll       Để GitHub Pages phục vụ nguyên file, không xử lý thêm
```

## Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `lam-web`), chọn **Public**.
2. Tải toàn bộ nội dung thư mục này lên (kéo thả vào trang repository, bấm **Commit changes**).
   Lưu ý: `.nojekyll` là file ẩn, trên Mac bấm Cmd + Shift + . để thấy rồi kéo cùng.
3. Vào **Settings › Pages** → **Source: Deploy from a branch** → chọn nhánh `main`, thư mục `/ (root)` → **Save**.
4. Sau 1–2 phút trang có địa chỉ `https://<tên-tài-khoản>.github.io/lam-web/`.
   Địa chỉ trang Quyền riêng tư (dán vào Google Play Console): `https://<tên-tài-khoản>.github.io/lam-web/privacy.html`.

## Cần cập nhật sau

- Nút **App Store / Google Play** và nút trong băng chuyền đang để `href="#"`: thay bằng link store khi app đã lên.
- Email hỗ trợ: `hanhstudio.app@gmail.com` (trong mọi trang).
- Ngày "Cập nhật lần cuối" ở trang Quyền riêng tư và Điều khoản: 15/11/2026.

Thiết kế gốc: canvas "UI – App đọc truyện audio" (các bảng Web).
