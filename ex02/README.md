# ex02 — "Bất đảo Trường Thành phi hảo hán…" Tour Banner

## Description

A Vietnamese travel promotion banner for a China tour rendered as a centered `820px` gold-gradient card. The exercise practises floating an image alongside justified paragraphs, clearfixes, CSS variables, text shadows, and responsive layout adjustments.

- `<article class="banner">` wraps the `<h1>` title, the floated image, and three `<p>` paragraphs.
- The `<h1>` reads `"Bất đảo Trường Thành phi hảo hán…"` and is centered with a subtle `text-shadow`.
- `<img class="anh-noi">` floats to the right (`float: right`) with `width="260"` and `height="173"`, while `.banner::after` clears the float.
- Three `<p>` blocks use `text-align: justify` to wrap cleanly around the floated image.
- Colours and shadows are declared once in `:root`: `--page-bg`, `--gold-top`, `--gold-bottom`, `--text-on-gold`, `--image-border`, `--card-shadow`.
- `@media (max-width: 700px)` reduces the banner padding and title font size, and unfloats `.anh-noi` (`float: none; width: 100%`) so the image stacks above the text on narrow screens.

## Installation & Run

```bash
git clone https://github.com/hoanviet20112007-png/CSE122-2551261030.git
cd CSE122-2551261030/ex02
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the banner renders immediately, no interaction is required.
2. Check that the Great Wall image (`images/van-ly-truong-thanh.jpg`) floats on the right with justified text wrapping around it.
3. Resize the window below `700px`: the image unfloats to full width above the text, and the padding and title size drop.

## Screenshot

![ex02 result](https://raw.githubusercontent.com/hoanviet20112007-png/CSE122-2551261030/main/ex02/images/ket-qua.png)

*Figure: ex02 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
