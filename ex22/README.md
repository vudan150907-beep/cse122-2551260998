# ex22 — Light / Dark Theme Switcher with CSS Variables & JS

## Description
An interactive Light/Dark theme demonstration page ("Chế độ Tối / Sáng") using CSS custom properties and a JavaScript toggle switch rendered at a desktop window width, with no external image assets. The exercise overrides `:root` light tokens (`--nen`, `--chu`, `--the`, `--vien`, `--nhan`) inside `body.toi` and animates theme changes with smooth `transition` rules.
- `index.html` structures `.thanh-dau` with the `"Chế độ Tối / Sáng"` heading and the `64px × 32px` pill toggle control (`.cong-gat`) with a sliding white thumb, loading `css/style.css` in `<head>` and `js/script.js` before `</body>`.
- `css/style.css` declares `:root` variables (`--nen: #ffffff`, `--chu: #0f172a`, `--the: #f1f5f9`, `--vien: #e2e8f0`, `--nhan: #2563eb`), `body.toi` overrides (`--nen: #0f172a`, `--chu: #e2e8f0`, `--the: #1e293b`, `--vien: #334155`, `--nhan: #60a5fa`), and smooth `transition` styling.
- `js/script.js` handles toggling `body.toi` and synchronizing the `.cong-gat` switch state on click, following the `cse122-2551260998/ex22` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex22

```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — verify the light theme (`#ffffff` background, `#2563eb` accent) and the `64px × 32px` `.cong-gat` toggle render in `.thanh-dau`.
2. Click `.cong-gat` to activate `body.toi` and confirm the thumb slides smoothly while colors shift to `#0f172a`, `#e2e8f0`, `#1e293b`, `#334155`, and `#60a5fa`.
3. Click `.cong-gat` again to return to the `:root` light theme without page reload.

## Screenshot
<img width="882" height="525" alt="image" src="https://github.com/user-attachments/assets/85e8f896-5817-467f-84cf-f4b8c9be28d3" />


Figure: `ex22` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
