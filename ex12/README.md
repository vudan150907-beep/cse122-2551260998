# CSE122 — Bài 12: Ứng dụng In lịch tờ theo Ngày – Tháng – Năm

## Description
Bài thực hành số `12` (`ex12`) thuộc môn **CSE122**, xây dựng ứng dụng mô phỏng tờ lịch bloc truyền thống kết hợp biểu mẫu tra cứu Ngày – Tháng – Năm bằng HTML5, CSS3 và JavaScript (`new Date(year, monthIndex, day)`, `Intl.DateTimeFormat('vi-VN', { weekday: 'long' })`, `new Date().getHours()`, xử lý sự kiện `submit` và `event.preventDefault()`). Khung chính rộng `420px` đặt trên nền lặp `images/Nen.gif`, gồm tờ lịch 4 dòng (`#ketqua` với `.nam`, `.thang`, `.ngay` cỡ `52px`, `.thu`), lời chào theo buổi (`#loi-chao` màu `#C62828` in nghiêng) và biểu mẫu `#formlich` viền `2px solid #1565C0`.

## Installation
1. Clone repository về máy và chuyển tới thư mục bài làm:
   ```bash
   git clone <url-repository-cua-ban>
   cd cse122-<ma-sinh-vien>/ex12
