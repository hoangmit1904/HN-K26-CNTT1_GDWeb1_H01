# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên:**Nguyễn Đăng Hoàng
- **Lớp:**CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Chat GPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://chatgpt.com/share/6b3608bf-4cbc-83ee-8239-aa9664e6142c

## 4.7. Responsive mobile-first

- [x] Ảnh co giãn: `width: 100%; height: auto;` trong `.card img`.
- [x] Khối thẻ: mặc định 1 thẻ/hàng; từ 600px là 2 thẻ/hàng; từ 1024px là 3 thẻ/hàng.
- [x] Cột bên: dưới 1024px xếp phía trên nội dung; từ 1024px hiển thị cùng hàng bên trái nội dung.

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px` | Ảnh có tỉ lệ khác nhau bị kéo méo vì chiều cao bị cố định, có thể thấy ở mọi bề rộng. | Dùng `height: auto` và giữ `width: 100%`. |
| 2 | Dòng 25 và 32: `flex-basis: 33.33%` / `48%` | Khi cộng thêm `gap`, tổng chiều rộng các thẻ có thể vượt chiều rộng hàng, làm số thẻ trên hàng không đúng mong muốn. | Tính trừ khoảng gap: 2 thẻ dùng `calc(50% - 8px)`; 3 thẻ dùng `calc((100% - 32px) / 3)` nếu gap là 16px. |
| 3 | Dòng 29–33 đặt media query 768px sau media query 1024px | Ở màn hình từ 1024px trở lên, quy tắc 48% ở phía sau ghi đè quy tắc 33.33%, khiến bố cục desktop không còn đúng 3 thẻ/hàng. | Sắp xếp media query theo thứ tự tăng dần và đặt quy tắc 1024px sau cùng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | Dự kiến 1 | Đo thực tế trong DevTools | Không (cần kiểm tra) |
| 768px | Dự kiến 2 | Đo thực tế trong DevTools | Không (cần kiểm tra) |
| 1280px | Dự kiến 3 | Đo thực tế trong DevTools | Không (cần kiểm tra) |

**Lưu ý:** Các số thẻ là kết quả dự kiến theo CSS. Hãy mở trang `banhxe/index.html`, bật DevTools (F12), chọn chế độ thiết bị và lần lượt đặt chiều rộng 390px, 768px, 1280px. Chọn thẻ đầu tiên trong `.card-list` để đọc `width` ở mục Computed, đồng thời kiểm tra trang có thanh cuộn ngang hay không; điền số đo thực tế vào bảng trước khi nộp.

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

[Điền sau khi kiểm tra thực tế bằng DevTools.]
