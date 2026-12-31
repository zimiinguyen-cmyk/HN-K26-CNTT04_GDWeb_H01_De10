# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Nguyễn Ngọc Tuấn Anh
- **Lớp:** CNTT04
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/842f4309-034a-430d-a644-abe0cdcd3554

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [x] Ảnh co giãn
- [ ] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px;` (trong `img`) | Ở mọi bề rộng, chiều cao ảnh bị cố định 300px trong khi chiều rộng thay đổi nên ảnh méo, không giữ tỉ lệ. Trên trang này `.hero-img` và `.card-img img` có sẵn `height: auto` ghi đè nên lỗi bị che; ảnh không có quy tắc riêng sẽ bị méo. | Đổi thành `height: auto;` và dòng 3 thành `max-width: 100%;` |
| 2 | Dòng 23: `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua cả khối. Từ 768px trở lên vẫn 1 thẻ mỗi hàng, `.hero` vẫn xếp dọc, ảnh vẫn rộng 100%. | Đổi thành `@media (min-width: 768px)` |
| 3 | Dòng 33: `flex-basis: 33.33%;` (trong `.card`) | Khi đã sửa lỗi 2, từ 768px trở lên: 3 thẻ x 33.33% cộng 2 khoảng `gap` vượt quá 100% nên chỉ còn 2 thẻ mỗi hàng, thẻ thứ 3 rớt xuống hàng dưới. | Đổi thành `flex-basis: 31%;` để chừa chỗ cho `gap` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
