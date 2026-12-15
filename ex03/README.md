# ex03 — "Vịnh Hạ Long" Article Page

## Description

A Vietnamese travel article about Ha Long Bay rendered as a centered `820px` card over a sky-to-sea vertical gradient background. The exercise practises article layout with a highlighted lead paragraph (sapo), drop-cap styling, floated imagery, CSS variables, and responsive adjustments.

- `<article class="bai-viet">` wraps the `<h1>` title, `.sapo` lead paragraph, `.anh-vinh-ha-long` image, and two `.than-bai` body paragraphs.
- The `<h1>` reads `"Vịnh Hạ Long – Kỳ quan thiên nhiên thế giới"` and is centered in `--ink`.
- `.sapo` highlights the introductory paragraph with a solid `--ink` background, white italic text (`--on-ink`), and rounded corners.
- `<img class="anh-vinh-ha-long">` (`images/vinh-ha-long.jpg`) floats to the right (`float: right`, `width: 260px`) while `.bai-viet::after` clears the float.
- `.than-bai::first-letter` styles a `3rem` floated drop cap in `--ink` for each body paragraph.
- Colours and shadows are declared once in `:root`: `--sky`, `--sea`, `--ink`, `--card-bg`, `--card-shadow`, `--on-ink`.
- `@media (max-width: 700px)` reduces body and card padding and scales down the `<h1>` font size.

## Installation & Run

```bash
git clone https://github.com/hoanviet20112007-png/CSE122-2551261030.git
cd CSE122-2551261030/ex03
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the article card renders centered on the gradient background, no interaction is required.
2. Check that the `.sapo` lead box appears above the floated Ha Long Bay image (`images/vinh-ha-long.jpg`).
3. Verify both `.than-bai` paragraphs display a large floated drop cap (`::first-letter`) and justified text.
4. Resize the window below `700px`: the padding and title size drop.

## Screenshot

![ex03 result](https://raw.githubusercontent.com/hoanviet20112007-png/CSE122-2551261030/main/ex03/images/ket_qua.png)

*Figure: ex03 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
