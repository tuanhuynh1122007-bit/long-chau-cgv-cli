# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Tiêu chí (`str`: `"1"`, `"2"`, `"3"`, có thể có khoảng trắng) | Danh sách các suất đã sắp xếp theo đúng tiêu chí bằng `sorted`, không sửa lịch gốc | `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| 2. Đặt vé | Mã suất (`str`, không phân biệt hoa thường), số vé (`str` biểu diễn số nguyên dương) | `Đã đặt vé suất <mã>, còn <n> ghế` | `Lỗi: Không có suất <mã>` / `Lỗi: Suất <mã> đã hết vé` / `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. Xem suất còn vé | Không cần nhập | Danh sách các suất có ghế trống `> 0`, sắp xếp như tiêu chí `"1"` | Không có (danh sách rỗng nếu tất cả hết vé) |
| 4. Thoát | Chọn `"4"` | `Tạm biệt!` và kết thúc chương trình | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `shows = make_shows()`.
2. Lặp vô hạn:
   - In menu chính (`1`–`4`) và đọc lựa chọn `choice`.
   - `choice == "1"`: in menu tiêu chí (`1`–`3`), đọc `criterion`, gọi `sort_shows(shows, criterion)` và in kết quả bằng `show_rows`. Bắt `ValueError` và in `Lỗi: <thông báo>`.
   - `choice == "2"`: đọc mã suất `code` và số vé `seats_text`, gọi `book(shows, code, seats_text)` và in `Đã đặt vé suất <mã>, còn <n> ghế`. Bắt `ValueError` và in `Lỗi: <thông báo>`.
   - `choice == "3"`: gọi `still_open(shows)` và in bằng `show_rows`.
   - `choice == "4"`: in `Tạm biệt!` rồi thoát vòng lặp.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Trong Python, hai tuple được so sánh **theo từng phần tử từ trái sang phải** (thứ tự từ điển): nếu phần tử thứ nhất bằng nhau thì mới so tiếp phần tử thứ hai, cứ thế cho đến khi phân định được lớn/nhỏ.

Khóa tuple cho mỗi suất `s = [mã, phim, giờ, phòng, ghế_trống]`:
- Tiêu chí `"1"` (giờ tăng, phòng tăng): `(s[2], s[3])`
- Tiêu chí `"2"` (ghế trống giảm, giờ tăng, phòng tăng): `(-s[4], s[2], s[3])`
- Tiêu chí `"3"` (tên phim A–Z, giờ tăng): `(s[1], s[2])`

Chạy tay tiêu chí `"2"` trên 6 suất mẫu:

| Mã | Phim | Giờ | Phòng | Ghế trống | Khóa `(-ghế, giờ, phòng)` |
|---|---|---|---|---|---|
| `S01` | Lật Mặt 8 | `19:30` | 3 | 42 | `(-42, "19:30", 3)` |
| `S02` | Doraemon | `09:15` | 1 | 120 | `(-120, "09:15", 1)` |
| `S03` | Lật Mặt 8 | `09:15` | 2 | 42 | `(-42, "09:15", 2)` |
| `S04` | Mai | `21:50` | 1 | 0 | `(0, "21:50", 1)` |
| `S05` | Doraemon | `14:00` | 2 | 80 | `(-80, "14:00", 2)` |
| `S06` | Mai | `19:30` | 1 | 42 | `(-42, "19:30", 1)` |

Thứ tự sau khi xếp tăng dần theo khóa:
1. `S02`: `(-120, "09:15", 1)`
2. `S05`: `(-80, "14:00", 2)`
3. `S03`: `(-42, "09:15", 2)`
4. `S06`: `(-42, "19:30", 1)`
5. `S01`: `(-42, "19:30", 3)`
6. `S04`: `(0, "21:50", 1)`

## 4. Vì sao reverse=True sai

Nếu dùng khóa `(s[4], s[2], s[3])` kèm `reverse=True`, Python sẽ đảo chiều **toàn bộ** các thành phần của khóa (cả ghế trống, cả giờ, cả phòng). Trong nhóm 3 suất cùng 42 ghế (`S03`, `S06`, `S01`), thứ tự sẽ bị đảo thành:
- Sai: `S01` (`19:30`, P3) → `S06` (`19:30`, P1) → `S03` (`09:15`, P2) (giờ muộn trước giờ sớm, phòng lớn trước phòng nhỏ).
- Đúng: `S03` (`09:15`, P2) → `S06` (`19:30`, P1) → `S01` (`19:30`, P3).

## 5. Big-O, sorted và list.sort()

- **Big-O của `sort_shows`**: Python dùng thuật toán Timsort trong `sorted()`, có độ phức tạp thời gian $O(n \log n)$ trong trường hợp xấu nhất/trung bình ($O(n)$ khi gần như đã xếp sẵn) và không gian $O(n)$.
- **`sorted(shows, ...)`** trả về một **list mới** đã sắp xếp và giữ nguyên thứ tự gốc của `shows`.
- **`shows.sort(...)`** sắp xếp **tại chỗ** (làm mất thứ tự gốc của `shows`) và trả về `None` để nhắc lập trình viên rằng hàm đã sửa trực tiếp đối tượng gốc.
