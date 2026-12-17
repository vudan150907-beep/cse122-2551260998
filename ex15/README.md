# ex15 — Simple Pocket Calculator

## Description

A functional pocket calculator web application rendered as a centered `320px` dark shell (`#111827`). The exercise practises CSS Grid keypad layout (`4` columns × `5` rows), `grid-column: span 2` for the `0` button, event handling, and safe mathematical expression evaluation without `eval()`.

- `<section class="calculator">` wraps a two-line `.calc-screen` (`#022c22` background, `#4ade80` monospace text, right-aligned) showing `.calc-expression` on top and `.calc-result` (`34px`) below.
- `.calc-keypad` uses `display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px` with digit/decimal buttons (`.btn-num` in `#25313f`), `.btn-zero` spanning 2 columns, operator buttons (`.btn-op` in `#0d6efd` for `( )`, `%`, `÷`, `×`, `−`, `+`), clear button (`.btn-clear` in `#dc2626`), and equals button (`.btn-equals` in `#16a34a`).
- `js/script.js` tokenizes input (`tokenize`), converts infix tokens to Reverse Polish Notation (`toRpn`), and evaluates safely with operator precedence, unary negation, `%`, and parentheses.
- Colours are declared once in `:root`: `--bg-page`, `--calc-bg`, `--screen-bg`, `--screen-text`, `--btn-num`, `--btn-op`, `--btn-clear`, `--btn-eq` (with hover states).

## Installation & Run

```bash
git clone https://github.com/vudan150907-beep/cse122-2551260998.git
cd cse122-2551260998/ex15
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the calculator renders centered on the dark background (`0` on the display).
2. Click digits and operators (e.g. `8`, `×`, `8`, `=`) to evaluate expressions and see both the expression line and result update.
3. Test `( )`, `%`, decimal `.`, and `C` to clear the display.

## Screenshot

![ex15 result](images/ex15-ket-qua.png)

*Figure: ex15 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
