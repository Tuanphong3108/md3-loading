# Loading Screen (M3E)

Màn hình chờ (splash) dùng chung: tên app + "By ..." + vòng quay `<m3e-loader>`, đợi trang + phông chữ + icon tải xong rồi trượt lên và mờ dần. Tách từ app Media Player (`Tuanphong3108/music-player`).

## Cách dùng

Chép 3 file trong thư mục này vào repo (hoặc trỏ thẳng tới GitHub Pages của repo này), rồi:

```html
<link rel="stylesheet" href="loading-screen/loading-screen.css">
<!-- ngay đầu <body> -->
<script src="loading-screen/m3e-loader.js"></script>
<script src="loading-screen/loading-screen.js"
        data-title="Tên app" data-by="By Phong VN" data-report-mail="mail@example.com"></script>
```

Cần các biến màu Material (`--md-sys-color-surface`, `-primary`, `-on-surface`, `-secondary-container`).

## Cấu hình (`data-*` trên thẻ script hoặc `window.LoadingScreenConfig`)

| Khoá | Mặc định | Ý nghĩa |
|---|---|---|
| `title` | Media Player | chữ lớn ở giữa |
| `by` | By Phong VN | dòng nhỏ bên dưới |
| `reportMail` | phongvn406@gmail.com | địa chỉ mail của nút BÁO CÁO (hiện sau ~8 giây nếu bị kẹt) |
| `reportLabel`, `reportTitle` | BÁO CÁO / Báo cáo lỗi khẩn cấp | chữ của nút |
| `font` | Google Sans Flex | phông cần đợi |
| `iconFont` | Material Symbols Rounded | đặt `""` nếu app không dùng |
| `minShow` / `maxWait` / `doneMs` | 700 / 6000 / 1300 (ms) | tối thiểu hiện / trần chờ / chờ animation trượt xong |
| `autoFinish` | true | `false` = tự gọi `LoadingScreen.finish()` khi app sẵn sàng |

CSS có thể đổi `--ls-font`, `--ls-spring-spatial`, `--ls-spring-effects`.

## API và sự kiện

- `LoadingScreen.finish()` ẩn có animation, `LoadingScreen.finishNow()` ẩn ngay, `LoadingScreen.isActive()`.
- Sự kiện `loading-done` (và `mp-loading-done`, tên cũ) bắn khi ẩn xong. `<html>` có class `lo-active` trong lúc đang hiện.
- Móc tuỳ chọn: `window.__splashSeasonPre(overlay)` trả về số ms cần chờ thêm trước khi chữ trượt lên.

Đừng đổi các id: `loading-overlay`, `loading-title`, `loading-by`, `loading-ind`, `loading-report-btn`, và các class `.ready` / `.fin` / `.done`.
