# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

**Chức năng 1 - Xem sơ đồ ghế**

- Nhập: không nhập gì
- Ra: sơ đồ các hàng (`.` là trống, `X` là đã đặt) kèm dòng MÀN HÌNH, rồi `Còn trống <a>/<n> ghế`

**Chức năng 2 - Đặt ghế**

- Nhập: tên ghế như `C5`
- Ra: `Đã đặt ghế C5.`
- Bẫy (sơ đồ giữ nguyên, in `Lỗi: ...`):
  - Tên sai dạng (`5B`, `CC5`, `C`, `C-1`, bỏ trống): `Ghế không hợp lệ`
  - Ghế ngoài phòng (`F1`, `A11`, `A0`): `Ghế ngoài phòng chiếu`
  - Ghế đã có người đặt: `Ghế <ghế> đã có người đặt`
- Đặt một ghế hàng A không được làm đổi hàng khác (mỗi hàng là một list riêng)

**Chức năng 3 - Hủy ghế**

- Nhập: tên ghế như `C5`
- Ra: `Đã hủy ghế C5.`
- Bẫy: tên ghế sai hoặc ngoài phòng báo như trên; ghế đang trống thì `Lỗi: Ghế <ghế> chưa được đặt`

**Chức năng 4 - Tìm ghế ngồi cùng nhau**

- Nhập: số người k từ 1 đến 10
- Ra: `Gợi ý: <ghế đầu> đến <ghế cuối>` (hàng A trước, trong hàng từ trái sang phải)
- Bẫy: không có khối đủ k ghế thì in `Không còn đủ ghế liền nhau`; k ngoài 1 đến 10 hoặc không phải số nguyên thì in `Lỗi: Số người phải là số nguyên từ 1 đến 10`
- Các trường hợp biên: khối đúng bằng cả hàng (10 người, hàng B), khối nằm cuối hàng

**Menu**

- Nhập: lựa chọn 1 đến 5. Chọn 5 thì in `Chúc quý khách xem phim vui vẻ!` rồi dừng
- Bẫy: `abc`, `7`, Enter rỗng thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại

## 2. Luồng chương trình

1. Tạo phòng bằng `make_sample_hall()` (5 hàng x 10 ghế, đã đặt sẵn vài ghế)
2. Lặp mãi: in menu, đọc lựa chọn
3. Chọn 1: in `render(hall)`, rồi in `Còn trống a/n ghế` từ `free_count`
4. Chọn 2 hoặc 3: hỏi tên ghế, gọi `book` hoặc `cancel`. Có `ValueError` thì in `Lỗi: ...`
5. Chọn 4: hỏi số người, kiểm tra từ 1 đến 10, gọi `find_block` rồi in gợi ý hoặc báo hết ghế
6. Chọn 5 thì dừng, chọn sai thì báo lỗi rồi lặp lại

Kiểm chứng bằng `is` (đã chạy thử):

- Cách sai: `hall[0] is hall[1]` ra `True`. Gán `hall[0][1] = "X"` thì cả hai hàng đều thành `[".", "X", "."]`
- Cách đúng: `hall[0] is hall[1]` ra `False`. Gán `hall[0][1] = "X"` chỉ đổi hàng 0, hàng 1 vẫn `[".", ".", "."]`

## 4. Công thức chỉ số và Big-O

Công thức đổi tên ghế thành chỉ số (tính từ 0): chỉ số hàng = `ord(chữ cái) - ord("A")`, chỉ số ghế = `số ghế - 1`. Ví dụ `C5`: hàng `ord("C") - ord("A") = 2`, ghế `5 - 1 = 4`, tức `hall[2][4]`. Ngược lại tên ghế là `chr(65 + hàng)` rồi `ghế + 1`

Big-O theo R (số hàng) và C (số ghế mỗi hàng):

- Đặt ghế (và hủy ghế): O(1), vì chỉ đổi tên ghế ra chỉ số rồi truy cập `hall[hàng][ghế]`, không phụ thuộc kích thước phòng
- Đếm ghế trống: O(R x C), vì phải xét mọi ô của sơ đồ.
- Tìm khối ghế: O(R x C), vì mỗi hàng duyệt một lượt từ trái sang phải (giữ biến đếm số ghế trống liên tiếp), trường hợp xấu nhất phải duyệt cả phòng
