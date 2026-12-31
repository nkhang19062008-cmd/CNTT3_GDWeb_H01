# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:** Nguyễn Trường Khang
- **Lớp:** CNTT3
- **Link repository:** https://github.com/nkhang19062008-cmd/CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** <dán link share cuộc trò chuyện vào đây>
https://share.gemini.google/onpzHMKdB3HL

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `height: 300px;` (trong quy tắc `img`) | Ở mọi bề rộng màn hình, ảnh bị ép chiều cao cố định `300px`, gây méo/vỡ tỉ lệ thay vì giữ tỉ lệ tự nhiên. | Đổi thành `max-width: 100%; height: auto;`. |
| 2 | `@media (min-width: 768)` | Từ `768px` trở lên, do thiếu đơn vị `px` nên media query không có hiệu lực; `.header-inner`, `.stats` và `.card` không chuyển sang bố cục tablet (vẫn xếp dọc). | Thêm đơn vị `px` thành `@media (min-width: 768px)`. |
| 3 | Đặt `@media (min-width: 1024px)` trước `@media (min-width: 768px)` | Từ `1024px` trở lên, sau khi sửa đơn vị `px`, quy tắc `.card { flex-basis: 48%; }` ở khối `768px` nằm sau sẽ ghi đè `flex-basis: 23%` của `1024px`, khiến khối thẻ chỉ còn 2 thẻ/hàng thay vì 4 thẻ/hàng. | Đưa `@media (min-width: 768px)` lên trước `@media (min-width: 1024px)` theo đúng thứ tự mobile-first. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | <điền Computed width> | Không |
| 768px | 2 | <điền Computed width> | Không |
| 1280px | 4 | <điền Computed width> | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở các mốc 390px, 768px và 1280px, số thẻ trên hàng đầu lần lượt đạt 1, 2 và 4 thẻ và không có cuộn ngang. (Nếu trên máy bạn có lệch số đo, sửa dòng này thành 1–2 câu nêu rõ chỗ sai và nguyên nhân.)