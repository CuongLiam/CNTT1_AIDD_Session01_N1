# Bài N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước không bấm `Proceed` và lý do phải gõ lời sửa kế hoạch

Không bấm `Proceed` ngay khi thấy thẻ kế hoạch, mà phải **gõ lời sửa kế hoạch ngay ở Bước 1** ("Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi"), vì:

1. **Làm hỏng danh sách gốc:** `Array.prototype.sort` sắp xếp trực tiếp trên mảng đang có, làm đổi thứ tự của `tasks` gốc dùng cho màn hình lịch sử (trái với yêu cầu phải trả về danh sách mới và giữ nguyên danh sách gốc).
2. **Xử lý sai `due: null`:** Kế hoạch nói so sánh `due` bằng chuỗi, nên khi gặp việc chưa có hạn (`due: null`) sẽ dễ gây lỗi lúc chạy (nếu gọi phương thức chuỗi như `localeCompare`) hoặc xếp sai vị trí thay vì đưa về sau mọi việc có hạn.
3. **Bước 2 tách rời mơ hồ:** Chỉ nói "Đưa các việc đã xong xuống cuối" nhưng không nêu rõ phải giữ nguyên thứ tự theo hạn trong nhóm việc đã xong và giữ thứ tự cũ khi cùng hạn.

*(Lưu ý quy trình từ Lesson 03: vì thẻ Implementation Plan chỉ có nút `Proceed` và có thể tự hiện `Proceeded` sau 10–50 giây, cần đọc và gõ lời yêu cầu sửa kế hoạch ngay khi thẻ vừa xuất hiện.)*

## 2. Những trường hợp kế hoạch chưa nói tới

1. **Việc chưa có hạn (`due: null`):** Chưa quy định đưa việc có `due: null` xuống sau mọi việc có hạn (ở cả nhóm chưa xong lẫn nhóm đã xong).
2. **Cùng hạn (hoặc cùng `due: null`):** Chưa nói rõ phải giữ nguyên thứ tự ban đầu giữa các việc có cùng hạn.
3. **Sắp xếp trong nhóm việc đã xong:** Bước 2 mới nêu đưa việc đã xong xuống cuối, chưa nói rõ trong nhóm đã xong vẫn phải sắp xếp hạn sớm trước, `due: null` sau cùng.
4. **Giữ nguyên mảng gốc (tạo bản sao trước khi `sort`):** Chưa nói tới việc sao chép sang mảng mới để mảng đầu vào `list` không bị thay đổi.
5. **Trường hợp biên khi kiểm tra (danh sách rỗng `[]`, việc đã xong nhưng `due: null`):** Kế hoạch chỉ ghi "Chạy `npm test`" mà chưa nêu các tình huống cần có để kiểm chứng đủ các quy tắc trên.
