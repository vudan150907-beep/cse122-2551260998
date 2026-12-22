# ex28 — Travel Showcase with Bootstrap 6 Carousel & Tabs

## Description
A responsive travel itinerary showcase built with Bootstrap 6 (`6.0.0-alpha.2`) combining a scroll-snap carousel overlay and a 3-tab `nav-pills` switcher rendered at a desktop window width. The page constrains `.container` to `max-width: 900px`, styles `#trinh.carousel.carousel-overlay.slide` with utility-positioned captions (`position-absolute bottom-0 start-50 translate-middle-x`), and pairs `ul.nav.nav-pills` with `.tab-content` panes (`#t1`, `#t2`, `#t3`).
- `index.html` loads Bootstrap 6 CSS via CDN and JS as an ES module (`<script type="module">`), sets `.bg-1` with the `"Khám phá điểm đến"` heading, structures the 3-slide carousel (`Vịnh Hạ Long`, `Hang Sơn Đoòng`, `Thác Bản Giốc`), overlay controls (`.carousel-overlay-controls`), and the 3-tab pill switcher (`Giới thiệu`, `Lịch trình`, `Chi phí`).
- `css/style.css` constrains `.container` to `max-width: 900px` and sets `360px` `object-fit: cover` sizing on `.carousel-item img` (or supporting carousel image rules); loaded via `<link rel="stylesheet" href="css/style.css">`.
- `images/` holds the three relative-path destination photographs (`1-vinh-ha-long.jpg`, `2-son-doong.jpg`, `3-thac-ban-gioc.jpg`), following the `cse122-2551260998/ex28` submission structure.

## Installation & Run
```bash
git clone [https://github.com/vudan150907-beep/cse122-2551260998.git](https://github.com/vudan150907-beep/cse122-2551260998.git)
cd cse122-2551260998/ex28

```

Open `index.html` in Chrome or Edge. Internet access is required to load Bootstrap `6.0.0-alpha.2` from CDN; no build step is needed.

## Usage

1. Load the page — verify the `900px`-max-width container centers `"Khám phá điểm đến"`, `#trinh` displays Slide 1 (`images/1-vinh-ha-long.jpg`) with the semi-transparent bottom caption, and `#t1` (`Giới thiệu`) is active.
2. Click the `Trước` / `Tiếp` buttons or the 3 `.carousel-indicators` controls to cycle through `Vịnh Hạ Long`, `Hang Sơn Đoòng`, and `Thác Bản Giốc` at `360px` height.
3. Switch across `Giới thiệu` (`#t1`), `Lịch trình` (`#t2`), and `Chi phí` (`#t3`) in the centered `nav-pills` bar to confirm each `.tab-pane` updates cleanly.

## Screenshot
<img width="1175" height="770" alt="image" src="https://github.com/user-attachments/assets/112ca973-5a03-4fa1-a3da-d583ec262ad6" />


Figure: `ex28` rendered in Chrome at a desktop window width.

## Author & Contact

* Name: Vũ Thế Đan
* Student ID: 2551260998
* Course: CSE122 — Fundamental Web Application Development
* GitHub: https://github.com/vudan150907-beep

```

```
