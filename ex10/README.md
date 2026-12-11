# CSE122 — Bài 10: Trang Biểu mẫu liên hệ khách hàng (HTML5 Form)

## Description
Bài thực hành số `10` (`ex10`) thuộc môn **CSE122**, xây dựng trang biểu mẫu **“Liên hệ với chúng tôi”** có khung thẻ rộng `660px`, đầu form nền xanh cổ vịt đậm `#0f766e` chữ trắng, bố cục lưới 2 cột (`1fr 1fr`, `gap: 16px`) cho các trường ngắn (`Họ và tên` kiểu `text`, `Email` kiểu `email`, `Số điện thoại` kiểu `tel`, `Chủ đề` dùng `<select>`), ô `Nội dung` toàn chiều rộng (`<textarea rows="4">`), hộp kiểm `<input type="checkbox">` kèm nhãn đồng ý nhận email phản hồi, liên kết `<label for="...">` với `<input id="...">` và cặp nút `Gửi liên hệ` (`type="submit"`) / `Nhập lại` (`type="reset"`).

## Installation
1. Clone repository về máy và chuyển tới thư mục bài làm:
   ```bash
   git clone <url-repository-cua-ban>
   cd cse122-<ma-sinh-vien>/ex10
