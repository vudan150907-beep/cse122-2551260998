# ex27 — Travel Showcase with Bootstrap 6 Card, Dialog & Accordion

## Description
A responsive "Danh lam thắng cảnh" travel showcase built with Bootstrap 6 (`6.0.0-alpha.2`) combining an equal-height card grid, a native `<dialog>` detail modal, and an exclusive `<details>` accordion rendered at a desktop window width. The layout uses `.row.g-7` with `sm:col-6 lg:col-4`, a `div.accordion.theme-primary#ac` FAQ block (`name="ac"`), and an inline `<script type="module">` listener for `show.bs.dialog` to populate `#mdTitle` and `#mdBody` from `data-title` and `data-info`.
- `index.html` loads Bootstrap 6 CSS via CDN and JS as an ES module, sets `.bg-1` with the `.text-center.fg-danger` heading, structures the 3 destination cards (`Hang Sơn Đoòng`, `Đồng bằng sông Cửu Long`, `Động Phong Nha`), the 2-item `<details>` accordion (`Kinh nghiệm du lịch` open by default, `Chi phí dự kiến` closed), and `<dialog class="dialog" id="md">`.
- `css/style.css` sets `.card-img-top { height: 175px; object-fit: cover; }` and any supporting layout rules; loaded via `<link rel="stylesheet" href="css/style.css">`.
- `images/` holds the three relative-path photographs (`2-son-doong.jpg`, `5-mekong.jpg`, `6-phong-nha.jpg`), following the `cse122-2551260998/ex27` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex27

```

Open `index.html` in Chrome or Edge. Internet access is required to load Bootstrap `6.0.0-alpha.2` from CDN; no build step is needed.

## Usage

1. Load the page — verify `"Danh lam thắng cảnh"` centers in red, the 3 cards render across 3 columns on `lg` (`≥ 1024px`) with `175px` cropped images, and `"Kinh nghiệm du lịch"` starts open.
2. Click `"Chi tiết"` on any card to trigger `show.bs.dialog` and confirm `#mdTitle` and `#mdBody` display that destination's `data-title` and `data-info`, then close via `Esc` or `"Đóng"`.
3. Toggle `"Chi phí dự kiến"` in `#ac` to confirm exclusive `name="ac"` switching, and test viewport widths from mobile to `sm` and `lg`.

## Screenshot
<img width="1231" height="776" alt="image" src="https://github.com/user-attachments/assets/a1e7b29d-778f-4099-8c9e-24d746415fb4" />


Figure: `ex27` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
