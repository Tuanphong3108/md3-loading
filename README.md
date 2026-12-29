# md3-loading

Loading Indicator kiểu Material 3 Expressive (khối đổi hình + quay) và Splash Screen dùng chung cho các app của Phong VN.

Gồm 2 phần độc lập. Trang nào không cần splash thì chỉ dùng phần 1, hoặc nạp splash với `enabled=false`.

| Phần | File | Bắt buộc |
|---|---|---|
| 1. Vòng quay `<m3e-loader>` | `loading-screen/m3e-loader.js` | Có |
| 2. Splash Screen (tuỳ chọn) | `loading-screen/loading-screen.css` + `loading-screen/loading-screen.js` | Không |

Ngoài ra repo còn `Loading_Indicator.gif`, `Loading_Indicator.mp4` (bản gốc) và `404.html`.

## 1. Vòng quay (dùng riêng, không cần splash)

```html
<script src="loading-screen/m3e-loader.js"></script>
<m3e-loader style="--m3e-size:40px"></m3e-loader>
```

Document khác (cửa sổ PiP...): dùng `window.m3eLoaderSVG` và chèn chuỗi CSS `window.m3eLoaderCSS`.

## 2. Splash Screen (tuỳ chọn)

Lớp phủ "tên app + By ..." với vòng quay, đợi trang + phông + icon tải xong rồi trượt lên và mờ dần. Đặt ngay đầu `<body>`:

```html
<link rel="stylesheet" href="loading-screen/loading-screen.css">
<script src="loading-screen/m3e-loader.js"></script>
<script src="loading-screen/loading-screen.js"
        data-title="Tên app" data-by="By Phong VN"></script>
```

Cần các biến màu Material (`--md-sys-color-surface`, `-primary`, `-on-surface`, `-secondary-container`).

### Không dùng splash ở trang nào đó

Cách 1: không nạp `loading-screen.css` và `loading-screen.js` (cách sạch nhất).

Cách 2: giữ chung một đoạn HTML cho nhiều trang nhưng tắt ở trang này:

```html
<script src="loading-screen/loading-screen.js" data-enabled="false"></script>
```

hoặc `window.LoadingScreenConfig = { enabled: false }` đặt trước khi nạp. Khi tắt, script không dựng gì; `LoadingScreen.*` vẫn tồn tại (hàm rỗng) và sự kiện `loading-done` vẫn bắn một lần, nên code của app không cần rẽ nhánh.

### Cấu hình (`data-*` trên thẻ script, kebab-case, hoặc `window.LoadingScreenConfig`)

| Khoá | Mặc định | Ý nghĩa |
|---|---|---|
| `enabled` | true | false = tắt splash trên trang này |
| `title` | Media Player | chữ lớn ở giữa |
| `by` | By Phong VN | dòng nhỏ bên dưới |
| `showReport` | false | true = hiện nút BÁO CÁO (mặc định ẩn) |
| `reportMail` | phongvn406@gmail.com | mail của nút BÁO CÁO (chỉ khi `showReport` = true, hiện sau ~8 giây nếu bị kẹt) |
| `reportLabel`, `reportTitle` | BÁO CÁO / Báo cáo lỗi khẩn cấp | chữ của nút |
| `font` | Google Sans Flex | phông cần đợi |
| `iconFont` | Material Symbols Rounded | đặt `""` nếu app không dùng |
| `minShow` / `maxWait` / `doneMs` | 700 / 6000 / 1300 (ms) | tối thiểu hiện / trần chờ / chờ animation trượt xong |
| `autoFinish` | true | false = tự gọi `LoadingScreen.finish()` khi app sẵn sàng |

CSS đổi được `--ls-font`, `--ls-spring-spatial`, `--ls-spring-effects`.

### API và sự kiện

- `LoadingScreen.finish()` ẩn có animation, `LoadingScreen.finishNow()` ẩn ngay, `LoadingScreen.isActive()`.
- Sự kiện `loading-done` (và `mp-loading-done`, tên cũ) trên `window` khi ẩn xong. `<html>` có class `lo-active` lúc đang hiện.
- Móc tuỳ chọn: `window.__splashSeasonPre(overlay)` trả về số ms chờ thêm trước khi chữ trượt lên.

Đừng đổi các id `loading-overlay`, `loading-title`, `loading-by`, `loading-ind`, `loading-report-btn` và các class `.ready` / `.fin` / `.done`.
