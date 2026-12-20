# ex25 — Travel Landing Page with Bootstrap 6 Navbar & Grid

## Description
A responsive travel landing page for `CSE.TLU Travel` built with Bootstrap 6 (`6.0.0-alpha.2`), featuring a drawer-based expandable navbar (`lg:navbar-expand`), a utility-styled hero banner, a 12-column grid with breakpoint prefixes (`.row.g-7` and `.md:col-4`), and equal-height destination cards rendered at a desktop window width.
- `index.html` loads Bootstrap 6 CSS via CDN and JS as an ES module (`<script type="module">`), sets `<body class="bg-1">`, and structures `<nav class="navbar lg:navbar-expand bg-primary" data-bs-theme="dark">` with a `<dialog class="drawer drawer-end" id="menu">` menu (`Trang chủ`, `Điểm đến`, `Liên hệ`), the hero banner (`"Khám phá Việt Nam"`), three destination cards (`Vịnh Hạ Long`, `Thác Bản Giốc`, `Đỉnh Fansipan`), and the dark footer (`© 2026 CSE.TLU - Bootstrap 6`).
- `css/style.css` sets `.card-img-top { height: 180px; object-fit: cover; }` so all card images maintain identical height; loaded via `<link rel="stylesheet" href="css/style.css">`.
- `images/` holds the three relative-path destination photographs (`1-vinh-ha-long.jpg`, `3-thac-ban-gioc.jpg`, `4-fansipan.jpg`), following the `cse122-2551260998/ex25` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex25

```

Open `index.html` in Chrome or Edge. Internet access is required to load Bootstrap `6.0.0-alpha.2` from CDN; no build step is needed.

## Usage

1. Load the page at a desktop width (`≥ 1024px`) — verify the `bg-primary` navbar displays `CSE.TLU Travel` on the left, the right-aligned links (`ms-auto`), the `"Khám phá Việt Nam"` hero banner, and three equal-height cards across one row (`.md:col-4`).
2. Inspect the three card images (`1-vinh-ha-long.jpg`, `3-thac-ban-gioc.jpg`, `4-fansipan.jpg`) to confirm they crop evenly at `180px` height with aligned bottom `"Xem thêm"` buttons.
3. Resize the viewport below `1024px` to confirm the navigation collapses into the hamburger toggler, and click it to open the `<dialog class="drawer drawer-end">` menu.

## Screenshot
<img width="1508" height="752" alt="image" src="https://github.com/user-attachments/assets/87d944d2-1cb8-4fd1-ba96-8608781233bc" />


Figure: `ex25` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
