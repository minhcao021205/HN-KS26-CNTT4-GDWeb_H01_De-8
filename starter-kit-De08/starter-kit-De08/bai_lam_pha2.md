# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** ................................
- **Lớp:** ................................
- **Link repository:** ................................
- **Công cụ AI đã dùng:** ChatGPT
- **Link trò chuyện (Share):** ................................ 

## 4.7. Responsive mobile-first

Đã hoàn thiện trong `tranggiay/css/style.css`:
- Ảnh có `max-width: 100%` và `height: auto`, giữ đúng tỷ lệ.
- Danh sách thẻ dùng Flexbox và `flex-wrap`.
- Màn hình nhỏ: 2 thẻ/hàng; từ 768px: 3 thẻ/hàng; từ 1024px: 5 thẻ/hàng.
- Header xếp dọc dưới 768px và chuyển thành một hàng từ 768px.

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả | Cách sửa |
|---|---|---|---|
| 1 | `height: 300px` trong quy tắc `img` | Ảnh có chiều cao cố định; ảnh bìa/banner có thể bị kéo méo hoặc cắt khi tỷ lệ khung ảnh không phù hợp. | Dùng `height: auto` và `max-width: 100%`. |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px`, khiến điều kiện media query không hợp lệ; quy tắc bên trong không được áp dụng. | Sửa thành `@media (min-width: 768px)`. |
| 3 | `flex-basis: 31%` trong media query 768px (khi breakpoint được sửa) | Ở khoảng 768px đến dưới 1024px, 31% tạo bố cục khoảng 3 thẻ/hàng, nhưng cần kiểm tra đúng theo breakpoint và khoảng cách; quy tắc 1024px cũng phải đảm bảo 5 thẻ. | Dùng `flex-basis: calc((100% - 2rem) / 3)` từ 768px và `calc((100% - 4rem) / 5)` từ 1024px, với `gap: 1rem`. |

## 4.9. Kiểm chứng bằng DevTools

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | 2 | Đo bằng DevTools | Không (cần kiểm tra thực tế) |
| 768px | 3 | Đo bằng DevTools | Không (cần kiểm tra thực tế) |
| 1280px | 5 | Đo bằng DevTools | Không (cần kiểm tra thực tế) |

**Lưu ý:** Cần mở website bằng Live Server và đo chiều rộng thẻ thực tế trong DevTools để điền số liệu chính xác theo máy/trình duyệt kiểm tra.
