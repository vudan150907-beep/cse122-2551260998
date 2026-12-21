# ex26 — Web Programming Club Registration Form with Bootstrap 6

## Description
A responsive club registration form ("Đăng ký Câu lạc bộ Lập trình Web") built with Bootstrap 6 (`6.0.0-alpha.2`) and client-side validation rendered at a desktop window width, with no external image assets. The page centers a `.card.club-card.shadow-sm.mx-auto` container (`max-width: 720px`) with a `.bg-success` header, a 2-column form grid (`form.row.g-5` + `.md:col-6`), `.form-field` controls, radio/checkbox inputs, and a JavaScript-driven `.alert.theme-success` confirmation box.
- `index.html` loads Bootstrap 6 CSS via CDN and JS as an ES module, sets `<body class="bg-1 py-7">`, structures `#frmClb` (`data-bs-validate`) with all 6 rows (name/ID, email/class `<select class="form-control">`, horizontal `.radio` skills, `<textarea>`, required `.check`, and `Nhập lại` / `Đăng ký ngay` buttons), includes the hidden `#ketQua` alert, and loads `js/script.js` before `</body>`.
- `css/style.css` defines `.club-card { max-width: 720px; }` and any supporting layout tweaks; loaded via `<link rel="stylesheet" href="css/style.css">`.
- `js/script.js` intercepts submit (`preventDefault()`), runs `checkValidity()`, reveals `#ketQua` with `"Đăng ký thành công: Họ tên (Mã SV - Lớp) | Kỹ năng: …"`, and hides `#ketQua` again on reset.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex26

```

Open `index.html` in Chrome or Edge. Internet access is required to load Bootstrap `6.0.0-alpha.2` from CDN; no build step is needed.

## Usage

1. Load the page — verify the `720px`-max-width card centers with the green `.bg-success` header, two-column `md:col-6` inputs, horizontal skill radios, and hidden `#ketQua` alert.
2. Fill in required fields (`hoTen`, `maSv`, `email`, `lop`, radio, and commitment checkbox) and submit to confirm `#ketQua` appears without reloading.
3. Click `Nhập lại` to reset the form fields and verify `#ketQua` returns to `d-none`.

## Screenshot
<img width="906" height="687" alt="image" src="https://github.com/user-attachments/assets/3bfdce60-418d-4160-b2b4-3f85bda9323f" />


Figure: `ex26` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
