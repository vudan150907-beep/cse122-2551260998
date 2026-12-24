# ex30 — Admin Dashboard with Bootstrap 6

## Description
A responsive full-height admin dashboard ("Bảng điều khiển quản trị — CSE.TLU Admin") built with Bootstrap 6 (`6.0.0-alpha.2`) and rendered at a desktop window width, with no external image assets. The layout pairs a `230px` dark sidebar (`aside.sidebar.bg-inverse.fg-white`) with a fluid main workspace (`main.col.p-7`), featuring 4 KPI cards with `6px` progress bars (`128`, `96`, `32`, `7.8`) and a 4-chapter progress list group (`ul.list-group.list-group-flush`).
- `index.html` loads Bootstrap 6 CSS via CDN and JS as an ES module (`<script type="module">`), sets `body.bg-1` with `.container-fluid.px-0 > .row.g-0.min-vh-100`, structures the `CSE.TLU Admin` sidebar (`Tổng quan`, `Sinh viên`, `Bài tập`, `Báo cáo`), the `"Bảng điều khiển học phần Web"` header with `"+ Thêm bài tập"`, the 4 KPI cards (`.md:col-3`), and the `"Tiến độ theo chương"` list group.
- `css/style.css` sets `.sidebar { width: 230px; }`, `.progress { --bs-progress-height: 6px; }`, hover/focus states, responsive rules, and color-scheme tokens; loaded via `<link rel="stylesheet" href="css/style.css">`.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex30

```

Open `index.html` in Chrome or Edge. Internet access is required to load Bootstrap `6.0.0-alpha.2` from CDN; no build step is needed.

## Usage

1. Load the page at a desktop width — verify the `230px` sidebar stays flush against `main.col` (`g-0`, `min-vh-100`), with `Tổng quan` active and `"+ Thêm bài tập"` aligned on the right.
2. Inspect the 4 KPI cards (`Sinh viên: 128`, `Đã nộp: 96`, `Chưa nộp: 32`, `Điểm TB: 7.8`) to confirm `6px` progress bars and hover elevation.
3. Verify the `"Tiến độ theo chương"` list group displays all 4 chapters with their matching `theme-*` badges (`Hoàn thành 100%`, `Đang học 85%`, `Đang học 70%`, `Mới mở 50%`), and resize below `768px` to check responsive stacking.

## Screenshot
<img width="1622" height="947" alt="image" src="https://github.com/user-attachments/assets/32be350d-c4f5-488a-9922-3da2900d2068" />


Figure: `ex30` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
