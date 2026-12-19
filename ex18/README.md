# ex18 — Culinary Article ("Bông điên điển") & Two-Column Specialty List

## Description
A two-column editorial page ("Bông điên điển – Món ngon mùa nước nổi") paired with the "Hương vị miền Nam" sidebar box (`<aside>`) rendered at a desktop window width. The exercise practises modern CSS3 layout techniques, including a `2fr : 1fr` grid article frame, a first-paragraph drop cap (`p:first-of-type::first-letter`), a two-line heading with a smaller subtitle `<span>`, and a 7-item specialty list split via `columns: 2`.
- `index.html` renders the two-line `<h1>` (`#E65100`, `30px` main line and `0.6em` / `400` weight subtitle), the 2-column article container (left column with 2 paragraphs, right column with `images/Diendien.jpg` at `8px` radius), and the `<aside>` box ("Hương vị miền Nam", `2px solid #2E7D32` border, `#f4fbf4` background, italic green heading, 7-item `<ul>`).
- `css/style.css` defines `grid-template-columns: 2fr 1fr`, `gap: 24px`, `p:first-of-type::first-letter` (`3rem`, `#E65100`), and `columns: 2` for the specialty list; loaded via `<link rel="stylesheet" href="css/style.css">`.
- `images/Diendien.jpg` holds the article photo referenced by relative path, following the `cse122-2551260998/ex18` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex18

```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the two-line `#E65100` heading, 2-column article, and "Hương vị miền Nam" box render in place.
2. Check the first paragraph drop cap (`3rem`, `#E65100`) and confirm the second paragraph stays normal.
3. Inspect the `<ul>` inside `<aside>` (Bánh tráng Mỹ Lồng, bánh phồng Sơn Đốc; Dồi lươn rim nước cốt dừa; Bún mắm; Bún nước lèo Sóc Trăng; Nem lai Vung; Cốm dẹp; Bưởi Tân Triều) laid out in 2 columns.

## Screenshot
<img width="1165" height="687" alt="image" src="https://github.com/user-attachments/assets/d327e08e-249f-48c5-ac7c-3502353bd5ce" />


Figure: `ex18` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
