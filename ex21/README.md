# ex21 — 4-Region Portal Layout with CSS Grid Areas

## Description
A four-region web portal layout built with CSS Grid Areas to replace legacy `<frameset>` layouts, rendered at a desktop window width with a responsive `@media` collapse to a single column on mobile devices. The exercise uses `grid-template-areas: "banner banner banner" "menu main qc"` with a `#C62828` banner combining `Nen_banner.jpg` and `LogoTT.gif`, a `200px` vertical menu gradient (`#C62828` to `#8E0000`), a main content area, and an advertising column.
- `index.html` structures the four regions (`banner`, `menu`, `main`, `qc`), including the banner title `"Hệ thống bài tập Lập trình Web"` and the four navigation links (`Ngôn ngữ HTML`, `Ngôn ngữ JavaScript`, `Các đối tượng trong JavaScript`, `CSS và bố cục hiện đại`).
- `css/style.css` defines `grid-template-areas`, the `#C62828` to `#8E0000` menu gradient, `200px` sidebar sizing, and the mobile `@media` single-column rule; loaded via `<link rel="stylesheet" href="css/style.css">`.
- `images/` holds the relative-path assets (`LogoTT.gif`, `Nen_banner.jpg`, `Qcao01.gif`, `Qcao02.gif`), following the `cse122-2551260998/ex21` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex21

```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — verify the top banner (`#C62828` + `Nen_banner.jpg` + `LogoTT.gif`) spans all three columns above `menu`, `main`, and `qc`.
2. Check the `200px` vertical menu (`#C62828` to `#8E0000`) with all four links and confirm the ad assets (`Qcao01.gif`, `Qcao02.gif`) load in the `qc` region.
3. Resize the viewport to a mobile width to confirm the `@media` rule stacks the four regions into a single column.

## Screenshot
<img width="1400" height="967" alt="image" src="https://github.com/user-attachments/assets/67e32ff7-d2a4-437f-843d-32a8dd9c44d5" />


Figure: `ex21` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
