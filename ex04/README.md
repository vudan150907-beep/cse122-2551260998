# ex04 — "Thành Phố Đà Nẵng" Article Page

## Description

A Vietnamese city feature page about Da Nang rendered as a centered `850px` flex-column layout. The exercise practises multi-line headings, full-width cropped banner imagery with hover zoom, drop-cap styling, highlighted subheadings, CSS variables, and responsive adjustments.

- `<main class="bai-viet">` uses `display: flex; flex-direction: column; gap: 18px` to stack the `<h1>`, `.anh-banner`, `.doan-van` paragraphs, and `.tieu-de-phu` subheading.
- The `<h1>` reads `"Đà Nẵng"` with a `<span>` subtitle `"Thành Phố Đáng Sống"`, styled uppercase in `--primary`.
- `<img class="anh-banner">` (`images/da-nang.jpg`) spans `100%` width with `max-height: 280px`, `object-fit: cover`, and a `transform: scale(1.02)` hover transition (`0.3s ease`).
- `.doan-van::first-letter` styles a `3rem` floated drop cap in `--accent` for each body paragraph.
- `.tieu-de-phu` highlights the subheading `"Cầu Rồng – biểu tượng sông Hàn"` with a `--primary` background, `--on-primary` text, and right alignment.
- Colours are declared once in `:root`: `--primary`, `--accent`, `--page-bg`, `--on-primary`, `--rule`, `--muted`.
- `@media (max-width: 600px)` reduces body padding.

## Installation & Run

```bash
git clone https://github.com/hoanviet20112007-png/CSE122-2551261030.git
cd CSE122-2551261030/ex04
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the Da Nang article renders centered, no interaction is required.
2. Hover over the banner image (`images/da-nang.jpg`) to see the subtle `scale(1.02)` zoom transition.
3. Verify both `.doan-van` paragraphs display a red (`--accent`) floated drop cap (`::first-letter`) and the `.tieu-de-phu` bar is right-aligned.
4. Resize the window below `600px`: the outer body padding drops.

## Screenshot

![ex04 result](https://raw.githubusercontent.com/hoanviet20112007-png/CSE122-2551261030/main/ex04/images/ket_qua.png)

*Figure: ex04 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
