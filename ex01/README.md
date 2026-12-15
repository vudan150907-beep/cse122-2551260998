# ex01 — "Bốn Mùa" Poem Page

## Description

A Vietnamese four-season poem rendered as a centered `640px` card. The exercise practises text formatting, forced line breaks, horizontal rules, and class-based colouring of each stanza.

- `<article class="khung-tho">` wraps the `<h1>` title and three `<section class="kho-tho">` stanzas.
- The `<h1>` reads `"BỐN MÙA"` and is styled uppercase via `text-transform`.
- `<br>` breaks the lines inside each stanza, `<hr>` separates the three stanzas.
- `.kho-xanh` and `.kho-do` colour the stanzas through `var(--accent-blue)` and `var(--accent-red)`.
- Colours are declared once in `:root`: `--page-bg`, `--card-bg`, `--title-bg`, `--accent-red`, `--accent-blue`, `--border-grey`.
- `.khung-tho` fades a `box-shadow` in on hover with a `0.2s` transition.
- `@media (max-width: 700px)` reduces the card padding and the title font size.

## Installation & Run

```bash
git clone https://github.com/hoanviet20112007-png/CSE122-2551261030.git
cd CSE122-2551261030/ex01
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the poem renders immediately, no interaction is required.
2. Check the three stanzas are separated by a centered horizontal rule.
3. Hover the card to see the shadow transition.
4. Resize the window below `700px`: the padding and the title size drop.
5. Verify the third stanza reads `"Vẫn còn câu hát thì thầm quê hương"`.

## Screenshot

![ex01 result](https://raw.githubusercontent.com/hoanviet20112007-png/CSE122-2551261030/main/ex01/images/ket-qua.png)

*Figure: ex01 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
