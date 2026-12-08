# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

`playlist.add_first(code)` tăng `size` thêm 1. Trước đó node `ZM003` đã được gỡ khỏi chuỗi bằng `prev.next = prev.next.next`, nhưng `size` chưa giảm, nên số đếm thành 5. Cần giảm `playlist.size` đi 1 khi gỡ node. Trong cách sửa, node được chuyển trực tiếp thay vì xóa rồi tạo node mới, nên `size` được giữ nguyên và không cần cập nhật.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Khi gỡ node cuối `ZM004`, `prev.next` được đặt thành `None`, nhưng `tail` vẫn trỏ tới node `ZM004` vừa gỡ (nay không còn thuộc chuỗi từ `head`). Cần cập nhật `playlist.tail = prev` ngay lúc phát hiện node cần gỡ là tail.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng lặp xét `prev.next`, không xét `head`. Khi `ZM004` đã ở đầu, vòng lặp tìm không thấy nó ở các node tiếp theo; mã cũ vẫn gọi `add_first("ZM004")`, tạo thêm một node mới có cùng mã.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Khi không tìm thấy mã, vòng lặp kết thúc vì `prev.next is None`. Mã cũ không có nhánh phân biệt trường hợp này, vẫn gọi `add_first(code)` rồi trả về `True`, nên `ZM999` bị thêm dù không có sẵn.

## 5. Vì sao ZM005 không xuất hiện?

Do `tail` vẫn trỏ tới node `ZM004` đã bị tách khỏi chuỗi. `add_last` nối `ZM005` vào `tail.next` của node đó, thay vì nối vào node cuối có thể đi tới từ `head`; vì vậy duyệt từ `head` không thấy `ZM005`.

## 6. Vì sao danh sách rỗng báo AttributeError?

Khi danh sách rỗng, `prev` là `None`. Điều kiện `prev.next` cố truy cập thuộc tính `next` của `None`, gây `AttributeError`. Cần kiểm tra `head is None` trước khi duyệt và trả về `False`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Không thay đổi danh sách | `False` |
| Bài đã ở đầu | Giữ nguyên danh sách | `True` |
| Bài ở giữa | Tách node, nối lại chuỗi rồi đưa node lên đầu | `True` |
| Bài ở cuối | Tách node, cập nhật `tail` về node trước rồi đưa node lên đầu | `True` |
| Không có bài | Không thay đổi danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

Thời gian là **O(n)** trong trường hợp xấu nhất: cần duyệt tối đa `n` node để tìm bài hoặc xác định bài không có. Các thao tác cập nhật liên kết, `head` và `tail` sau khi tìm thấy đều là **O(1)**. Bộ nhớ phụ là **O(1)**.
