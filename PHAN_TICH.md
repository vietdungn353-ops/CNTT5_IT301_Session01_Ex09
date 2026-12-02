# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text` (`str`: chuỗi `"HH:MM"`) | `int` (giờ từ `0` đến `23`) | Bẫy 1 (thừa khoảng trắng, vd `" 09:05 "`): xóa khoảng trắng rồi trả về `9`; Bẫy 2 (sai định dạng / ngoài khoảng, vd `"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`): trả về `None` |
| `count_by_hour(times)` | `times` (`list[str]`: danh sách chuỗi thời điểm) | Tuple `(counts, invalid_count)`: `counts` là `list[int]` đúng 24 ô (ô `h` là số đơn giờ `h`), `invalid_count` (`int`) là số dòng lỗi | Bẫy 1: cộng vào ô giờ tương ứng; Bẫy 2: bỏ qua khỏi 24 ô và cộng `1` vào `invalid_count`; Bẫy 5 (rỗng hoặc toàn lỗi): `counts` gồm 24 số `0`, `invalid_count` là `0` hoặc tổng số dòng lỗi |
| `peak_hour_message(times)` | `times` (`list[str]`: danh sách chuỗi thời điểm) | `str`: `"Giờ cao điểm: HH:00 - HH:59 (X đơn). Bỏ qua Y dòng lỗi."` | Bẫy 1 & 2: đếm đúng giờ hợp lệ và ghi `Y` dòng lỗi; Bẫy 3 (bằng nhau): chọn khung giờ sớm hơn; Bẫy 4 (giờ 1 chữ số): đệm `0` ở đầu (`00:00 - 00:59`, `08:00 - 08:59`); Bẫy 5 (không có đơn hợp lệ): `"Chưa có đơn hàng hợp lệ. Bỏ qua Y dòng lỗi."` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử
- Một ngày chỉ có đúng 24 khung giờ tròn cố định (từ `0` đến `23`), và bài toán chỉ cần biết **số lượng đơn** theo từng giờ tròn chứ không cần lưu phút hay thông tin từng đơn riêng lẻ. Vì vậy chỉ cần một mảng `counts` gồm 24 ô đếm: gặp đơn hợp lệ ở giờ `h` thì tăng `counts[h]` lên `1`. Sau khi duyệt hết danh sách, chỉ cần quét 24 ô này là tìm được giờ cao điểm.
- Các ô khác 0 sau khi xử lý `times = ["20:15", " 09:05 ", "20:47", "13:30", "24:10", "21:02", "07:60", "20:59", "9:05", "13:01", "21:40"]` (và `3` dòng lỗi là `"24:10"`, `"07:60"`, `"9:05"`):

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

*(Các ô giờ còn lại đều có giá trị `0`.)*

## 3. Các bước kiểm tra trong parse_hour
Thứ tự kiểm tra chuỗi `text`:
1. Kiểm tra `text` là chuỗi `str`, sau đó xóa khoảng trắng hai đầu bằng `strip()`.
2. Kiểm tra độ dài chuỗi sau khi cắt khoảng trắng phải đúng bằng `5`.
3. Kiểm tra ký tự ở vị trí index `2` phải là dấu `":"`.
4. Kiểm tra 2 ký tự giờ (`cleaned[:2]`) và 2 ký tự phút (`cleaned[3:]`) đều là chữ số từ `'0'` đến `'9'`.
5. Chuyển 2 phần sang số nguyên `hour` và `minute` bằng `int()`.
6. Kiểm tra `0 <= hour <= 23` và `0 <= minute <= 59`. Đúng thì trả về `hour`, sai bất kỳ bước nào thì trả về `None`.

- **Vì sao phải kiểm tra độ dài và dấu `:` trước khi gọi `int()`?**
  - Nếu chưa kiểm tra độ dài và dấu `:` mà đã cắt chuỗi hoặc gọi `int()` ngay, các chuỗi lỗi như `""`, `"9:05"`, `"123:4"`, `"12-30"`, `"ab:cd"`, `"+1:00"` có thể gây lỗi `IndexError` hoặc `ValueError` làm chương trình dừng đột ngột (hoặc `int()` nhận nhầm dấu `+`, khoảng trắng). Kiểm tra định dạng trước giúp lọc sạch đầu vào và luôn trả về `None` an toàn.

## 4. Mã giả của peak_hour_message
```text
Hàm peak_hour_message(times):
    counts, invalid_count = count_by_hour(times)

    best_hour = 0
    max_orders = counts[0]
    Lặp h từ 1 đến 23:
        Nếu counts[h] > max_orders:   # dùng dấu > chặt (không dùng >=)
            max_orders = counts[h]
            best_hour = h

    Nếu max_orders == 0:
        Trả về "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."

    Định dạng best_hour thành 2 chữ số (thêm 0 ở đầu nếu < 10)
    Trả về "Giờ cao điểm: {HH}:00 - {HH}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."
```
- **Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau:** Vòng lặp duyệt `h` tăng dần từ `1` đến `23` và chỉ cập nhật `best_hour` khi `counts[h] > max_orders` (so sánh lớn hơn chặt, không có dấu `=`). Khi một giờ sau có số đơn bằng `max_orders`, điều kiện sai nên `best_hour` vẫn giữ khung giờ nhỏ (sớm hơn).

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

*(Với `n` là số phần tử trong `times`; `parse_hour` chỉ xử lý chuỗi thời điểm có độ dài cố định sau `strip()`, `count_by_hour` duyệt danh sách đúng 1 lần và chỉ dùng mảng cố định 24 ô đếm.)*

So với cách lưu tất cả các giờ rồi sắp xếp:
- **Về thời gian:** Lưu list rồi sắp xếp tốn $O(n \log n)$, chậm hơn $O(n)$ của cách 24 ô đếm khi `n` lên tới hàng trăm nghìn đơn.
- **Về bộ nhớ phụ:** Lưu tất cả các giờ vào list tốn $O(n)$ bộ nhớ tăng theo số đơn, trong khi cách 24 ô đếm chỉ tốn $O(1)$ cố định (luôn đúng 24 ô bất kể có bao nhiêu đơn).

## 6. Thêm khung giờ vắng nhất
- **Cần thêm gì vào thiết kế:** Không cần thêm mảng đếm hay cấu trúc lưu trữ mới. Vẫn dùng chính mảng `counts` 24 ô ở trên; trong lúc duyệt `h` từ `0` đến `23` để tìm `max_orders`, ta thêm hai biến `quietest_hour = None` và `min_orders = None` để tìm giờ vắng nhất trong các giờ có ít nhất 1 đơn (`counts[h] > 0`): nếu `counts[h] > 0` và (`min_orders is None` hoặc `counts[h] < min_orders`), cập nhật `min_orders = counts[h]` và `quietest_hour = h` (dùng `<` chặt để ưu tiên giờ sớm hơn nếu bằng nhau).
- **Độ phức tạp có thay đổi không:** Không thay đổi. Thời gian vẫn là $O(n)$ (vì bước duyệt 24 ô vẫn là $O(24) = O(1)$) và bộ nhớ phụ vẫn là $O(1)$ (chỉ thêm vài biến đơn lẻ).
