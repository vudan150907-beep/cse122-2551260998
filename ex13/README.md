# ex13 — Real-Time Digital Clock (`setInterval`)

## Description

A real-time 7-segment LED digital clock (`hh:mm:ss`) rendered as a centered `520px` card with a dynamic time-of-day greeting. The exercise practises `setInterval` updates, splitting tens (`Math.floor(n / 10)`) and ones (`n % 10`) digits to map onto GIF digit images (`00.gif`–`09.gif`), CSS variables, dark mode, and responsive layout.

- `<main class="clock-page">` centers `<section class="clock-card">` (`max-width: 520px`), which stacks `.led-screen` and `<p class="greeting-box">`.
- `.led-screen` (`#000000` background) displays six digit `<img>` elements (`#h-tens`, `#h-ones`, `#m-tens`, `#m-ones`, `#s-tens`, `#s-ones` using `images/00.gif`–`images/09.gif`) separated by two blinking `img.colon` elements (`#colon-1`, `#colon-2` using `images/haicham.gif`).
- `js/script.js` updates the clock every second via `setInterval(..., 1000)` and updates `#greeting` according to the current system hour.
- Colours and shadows are declared once in `:root` (with a `@media (prefers-color-scheme: dark)` override): `--bg-page`, `--card-bg`, `--led-bg`, `--greeting-bg`, `--greeting-color`, `--card-shadow`.
- `@media (max-width: 460px)` shrinks the `.led-screen` padding, gap, and digit/colon image dimensions for small screens.

## Installation & Run

```bash
git clone https://github.com/hoanviet20112007-png/CSE122-2551261030.git
cd cse122-2551260998/ex13
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the digital clock starts immediately and ticks every second in `hh:mm:ss` format.
2. Check that all six 7-segment LED digits (`00.gif`–`09.gif`) and the two blinking colons (`haicham.gif`) render inside the black `.led-screen` frame.
3. Verify the `#greeting` box displays the greeting matching the current system time (e.g. `"Chào buổi sáng"`, `"Chào buổi chiều!"`).
4. Resize the window below `460px`: the LED digit and colon sizes scale down cleanly.

## Screenshot

![ex13 result](images/ket-qua.png)

*Figure: ex13 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
