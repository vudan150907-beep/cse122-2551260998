# ex23 — Photo Gallery with Hover Zoom Effect

## Description
A 3-column scenic photo gallery ("Thư viện ảnh — Hiệu ứng Hover") displaying 6 landscape cards rendered at a desktop window width. The exercise practises modern CSS3 hover transitions, clipping overflow inside `.o-anh` (`overflow: hidden`), zooming images on hover (`.o-anh:hover img { transform: scale(1.12); }`), and overlaying location captions at the bottom edge with `position: absolute` and `linear-gradient`.
- `index.html` structures the 6 gallery cards inside the 3-column grid, each pairing an `<img>` element with a `.lop-phu` location overlay, and loads `css/style.css` via `<link rel="stylesheet" href="css/style.css">`.
- `css/style.css` defines the 3-column grid, `.o-anh` styling (`12px` border-radius, soft shadow, `overflow: hidden`), `180px` `object-fit: cover` images, hover zoom transitions, and bottom `.lop-phu` gradient overlays.
- `images/` holds the 6 relative-path landscape assets (`1-vinh-ha-long.jpg` through `6-phong-nha.jpg`), following the `cse122-2551260998/ex23` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex23

```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — verify all 6 cards (`1-vinh-ha-long.jpg` … `6-phong-nha.jpg`) render in a 3-column grid with `180px` height and `12px` rounded corners.
2. Hover over any `.o-anh` card to confirm the image scales smoothly (`scale(1.12)`) without spilling outside the frame.
3. Check the `.lop-phu` bar along the bottom edge of each card to confirm the transparent-to-dark gradient keeps location labels readable.

## Screenshot
<img width="1323" height="622" alt="image" src="https://github.com/user-attachments/assets/64ca99af-4b30-4aef-8ee4-ed00700dd6ee" />


Figure: `ex23` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep
