# ex14 — "6 Kỳ quan thiên nhiên Việt Nam" Card Grid Page

## Description

A Vietnamese natural wonders showcase page featuring 6 landmarks rendered as a 3-column CSS Grid of cards from a JavaScript data array. The exercise practises dynamic DOM rendering (`renderWonders()`), CSS Grid layout, CSS variables, hover elevation transitions, and responsive breakpoints.

- `<header class="main-header">` displays the centered yellow (`--title`: `#FFEB3B`) `<h1>` title over a dark green (`--primary`: `#2E7D32`) banner.
- `<p class="intro">` renders an italic green (`--intro`: `#1b5e20`) lead sentence separated by a bottom border.
- `js/script.js` defines the `kyQuan` array of 6 wonder objects and runs `renderWonders()` on `DOMContentLoaded` to populate `<section class="wonder-grid" id="wonder-grid">` with `<article class="wonder-card">` cards.
- Each `.wonder-card` displays a `150px`-tall `object-fit: cover` image with a `3px solid var(--primary)` bottom border, a numbered `<h2>` heading (`1.` to `6.`), and a description `<p>`, lifting `4px` on hover/focus-within.
- Colours are declared once in `:root`: `--primary`, `--title`, `--text`, `--intro`, `--background`, `--surface`.
- `@media (max-width: 760px)` switches `.wonder-grid` to 2 columns, and `@media (max-width: 520px)` switches it to 1 column while scaling down `<h1>`.

## Installation & Run

```bash
git clone https://github.com/vudan150907-beep/cse122-2551260998.git
cd cse122-2551260998/ex14
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — `renderWonders()` renders all 6 wonder cards in a 3×2 grid immediately.
2. Hover or focus any `.wonder-card` to see the `translateY(-4px)` lift and shadow transition.
3. Resize the window below `760px` (2 columns) and below `520px` (1 column) to verify the responsive grid.

## Screenshot

![ex14 result](images/ex14-ket-qua.jpg)

*Figure: ex14 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
