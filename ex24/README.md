# ex24 — 3-Tier Pricing Table

## Description
A responsive 3-column pricing table built with pure CSS (no Bootstrap), featuring a highlighted center `Pro` plan (`.plan.hot`) rendered at a desktop window width with no external image assets. The layout uses `repeat(3, 1fr)` grid tracks, vertical Flexbox cards with `flex: 1` feature lists so bottom action buttons align, and a mobile breakpoint (`≤ 768px`) that collapses to 1 column and removes `translateY(-10px)`.
- `index.html` structures the three pricing cards (`Starter` at `0 đ`, `Pro` at `499 k/tháng` with `Bootstrap 6` per the 10/12/2026 update, and `Team` at `1.2 tr/tháng`) and loads `css/style.css` via `<link rel="stylesheet" href="css/style.css">`.
- `css/style.css` defines the `repeat(3, 1fr)` grid, `.plan.hot` styling (`2px solid #4f46e5`, `transform: translateY(-10px)`, `box-shadow` with `rgba(79, 70, 229, 0.22)`), `#4f46e5` CTA button styling, vertical Flexbox alignment, and the `≤ 768px` responsive override.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex24

```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — verify all three plans (`Starter`, `Pro`, `Team`) render at equal height with action buttons aligned along the bottom edge.
2. Inspect the center `.plan.hot` (`Pro`) card to confirm the `2px solid #4f46e5` border, `translateY(-10px)` lift, `rgba(79, 70, 229, 0.22)` shadow, `#4f46e5` `"Đăng ký ngay"` button, and `Bootstrap 6` label.
3. Resize the viewport to `≤ 768px` to confirm the grid switches to 1 column and `translateY` on `.plan.hot` is removed.

## Screenshot
<img width="1267" height="645" alt="image" src="https://github.com/user-attachments/assets/89f4756b-e6fe-462b-842f-6c68154f88da" />


Figure: `ex24` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
