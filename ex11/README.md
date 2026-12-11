# CSE122 — Bài 11: Thư viện ảnh danh thắng Việt Nam (figure / figcaption)

## Description
Bài thực hành số `11` (`ex11`) thuộc môn **CSE122**, xây dựng thư viện ảnh 6 danh thắng Việt Nam (**Vịnh Hạ Long**, **Hang Sơn Đoòng**, **Thác Bản Giốc**, **Fansipan**, **Đồng bằng sông Cửu Long**, **Động Phong Nha**) trên giao diện nền tối `#0f172a` (chữ `#e2e8f0`, mô tả phụ `#94a3b8`), bố cục lưới 3 cột đều nhau `repeat(3, 1fr)` với `gap: 18px`, mỗi thẻ dùng cặp `<figure>` nền `#1e293b` bo góc `10px` (`margin: 0`) chứa `<img src="images/...">` cao `170px` (`object-fit: cover`) và `<figcaption>`.

## Installation
1. Clone repository về máy và chuyển tới thư mục bài làm:
   ```bash
   git clone <url-repository-cua-ban>
   cd cse122-<ma-sinh-vien>/ex11
