# ex29 — Student Results Table & Pagination with Bootstrap 6

## Description
A responsive academic results table ("Bảng kết quả học tập") with badges and pagination built using Bootstrap 6 (`6.0.0-alpha.2`), rendered at a desktop window width with no external image assets. The page places a `.card.shadow-sm` container over `body.bg-1`, pairing a semester badge (`.badge.badge-lg.theme-primary`), a 6-column `.table-responsive` table with `<thead data-bs-theme="dark">`, status badges (`.theme-success`, `.theme-warning`), and a centered `ul.pagination` bar.
- `index.html` loads Bootstrap 6 CSS via CDN and JS as an ES module (`<script type="module">`), renders the header (`"Bảng kết quả học tập"` and `"Học kỳ 2 - 2026"`), the 5-student table (`2251172001` through `2251172005`), pagination controls (`Trước`, `1`, `2`, `3`, `Sau`), and optional module script logic for switching `.active` page items.
- `css/style.css` holds supporting layout rules for the submission structure; loaded via `<link rel="stylesheet" href="css/style.css">`.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex29

```

Open `index.html` in Chrome or Edge. Internet access is required to load Bootstrap `6.0.0-alpha.2` from CDN; no build step is needed.

## Usage

1. Load the page — verify the `"Học kỳ 2 - 2026"` badge, `<thead data-bs-theme="dark">`, aligned rows (`.align-middle`), and `Đạt` / `Thi lại` badges render cleanly.
2. Click pages `1`, `2`, and `3` in `ul.pagination` to confirm the `.active` state and `aria-current="page"` update as expected.
3. Resize the viewport down to `375px` to confirm `.table-responsive` provides horizontal scrolling without breaking the card frame.

## Screenshot
<img width="1476" height="622" alt="image" src="https://github.com/user-attachments/assets/cdfbba2f-2a8e-4293-b761-a973dd7fef7c" />


Figure: `ex29` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
