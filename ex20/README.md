# ex20 — Image Effects Lab with CSS3 & SVG Filter

## Description
An interactive photo-effects laboratory upgrading legacy IE filters to modern CSS3 `filter`, `transform`, and SVG filter techniques rendered at a desktop window width. The exercise combines `.khung-anh` (`#1c2226` background, `12px` border-radius, `images/hoahong.gif`, and italic metallic gold `"Special For You"` text via `linear-gradient` and `background-clip: text`), a 13-button control bar (`.thanh-nut`), and smooth `transition` switching.
- `index.html` structures `.khung-anh` with `images/hoahong.gif`, the `"Special For You"` heading, the SVG `<filter id="song">` wave filter, and the 13 effect buttons (`Gray`, `Xray`, `Invert`, `Flip H`, `FlipV`, `Glow`, `Shadow`, `Bold Shadow`, `DropShadow`, `Blur`, `Wave`, `Mask`, `Alpha`).
- `css/style.css` defines the `#1c2226` showcase frame, metallic text clipping, `filter` and `transform` states (`grayscale`, `invert`, `drop-shadow`, `blur`, `opacity`, `scaleX(-1)`, `scaleY(-1)`), active button highlight (`#0d6efd`), and smooth transitions; loaded via `<link rel="stylesheet" href="css/style.css">`.
- `images/hoahong.gif` holds the animated source image referenced by relative path, following the `cse122-2551260998/ex20` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex20

```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — verify `Gray` (`grayscale(1)`) is active by default and `images/hoahong.gif` displays inside `.khung-anh` with the `"Special For You"` caption.
2. Click across the 13 buttons in `.thanh-nut` to confirm the active button highlights in `#0d6efd` and the image transitions smoothly.
3. Test `Flip H`, `FlipV`, `DropShadow`, `Blur`, and `Wave` (via SVG `#song`) to confirm both CSS3 and SVG filter effects apply cleanly.

## Screenshot
<img width="965" height="672" alt="image" src="https://github.com/user-attachments/assets/aff1fe6a-50d1-4cf3-87d6-e58c0267e2b7" />


Figure: `ex20` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
