# Phân tích và thiết kế: đơn thuốc An Khang

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| :--- | :--- | :--- | :--- |
| Tạo đơn | book, phone, raw_items | Đã tạo đơn: DTxxxx | Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0; Lỗi: Dòng thuốc sai dạng: <phần sai>; Lỗi: Thuốc lặp trong đơn: <MÃ> |
| Tra cứu danh sách đơn | book, phone | Các đơn: DT0001, DT0003 | Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0; Lỗi: Khách <số> chưa có đơn |
| Tra cứu thuốc mua nhiều nhất | book, phone | Mua nhiều nhất: VITC (4) | Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0; Lỗi: Khách <số> chưa có đơn |
| Hủy đơn | book, order_code | Đã hủy đơn DTxxxx | Lỗi: Không có đơn <MÃ> |
| Thoát | lựa chọn 4 hoặc EOF | Thoát vòng lặp | Nhập sai menu: Lỗi: Lựa chọn không hợp lệ |

## 2. Luồng chương trình

1. Khởi tạo `book` bằng `make_book()`, gồm 3 đơn mẫu `DT0001` đến `DT0003` và `next` bằng `4`.
2. Lặp vô hạn: in menu, đọc lựa chọn, bắt `EOF` để thoát.
3. Chọn 1: nhập số điện thoại và danh sách thuốc, gọi `add_order()`. Kiểm tra số điện thoại và từng dòng thuốc bằng `set` để chặn trùng không phân biệt hoa/thường. Chỉ khi hợp lệ mới tạo mã `DTxxxx`, tăng `next`, cập nhật `orders` và `by_phone`. Nếu lỗi thì in thông báo lỗi và giữ nguyên `next`.
4. Chọn 2: nhập số điện thoại và chọn 1 hoặc 2. Nhánh 1 gọi `orders_of()`. Nhánh 2 gọi `top_medicine()`, cộng dồn số lượng qua các đơn của khách, chọn lớn nhất bằng so sánh lớn hơn nghiêm ngặt (`>`) để hòa thì giữ thuốc trước. Nếu lỗi thì in thông báo lỗi.
5. Chọn 3: nhập mã đơn, gọi `cancel_order()` để xóa khỏi `orders`, gỡ mã khỏi `by_phone` và xóa khóa nếu rỗng. Nếu lỗi thì in thông báo lỗi.
6. Chọn 4: thoát. Các lựa chọn khác: in thông báo lỗi.

## 3. Hai dict sau từng thao tác

| Thao tác | orders | by_phone |
| :--- | :--- | :--- |
| Khởi tạo `make_book()` | DT0001: 0912345678 (PARA x2, VITC x1), DT0002: 0987654321 (AMOX x1), DT0003: 0912345678 (VITC x3) | 0912345678: DT0001, DT0003; 0987654321: DT0002 |
| Menu 2 -> 1 (0912345678) | Không đổi | Không đổi |
| Menu 2 -> 2 (0912345678) | Không đổi | Không đổi |
| Menu 1 lỗi lặp (PARA x1, VITC x2, para x3) | Không đổi (next vẫn 4) | Không đổi |
| Menu 1 lỗi dạng (AMOX 2) | Không đổi (next vẫn 4) | Không đổi |
| Menu 1 hợp lệ (0987654321, PARA x2) | Thêm DT0004: 0987654321 (PARA x2), next thành 5 | 0987654321: DT0002, DT0004 |
| Menu 3 hủy DT0002 | Xóa DT0002 | 0987654321: DT0004 |

## 4. Thời điểm tạo mã đơn và Big-O tra theo khách

- Vì sao tạo mã đơn sau khi kiểm tra xong dữ liệu: Tránh nhảy số mã đơn khi đơn bị từ chối và tránh ghi dở dang vào `orders` và `by_phone` nếu dòng thuốc phía sau lỗi.
- Big-O tra theo khách: Dùng `by_phone` cho thời gian tra cứu khóa trung bình O(1), lấy danh sách mã mất O(m) với m là số đơn của khách, tìm thuốc mua nhiều nhất mất O(k) với k là tổng dòng thuốc của khách. Nếu duyệt list toàn bộ đơn, mỗi lần tra mất O(N) với N là tổng số đơn cả chuỗi, nên 3.000 lần tra mất O(3000 * N) và dễ vượt 3 giây.