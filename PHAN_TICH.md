# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Xem lịch |Tiêu chí (str: 1, 2, 3) |Danh sách suất chiếu đã sắp xếp |Lỗi: Tiêu chí phải là 1, 2 hoặc 3 |
|Đặt vé |Mã suất (str), số vé (str) |Mã suất và số ghế còn lại |Không có suất, hết vé hoặc số vé không hợp lệ |
|Xem suất còn vé |Không có |Danh sách suất còn ghế, xếp theo giờ |Không có suất còn vé thì danh sách rỗng |
|Thoát |Lựa chọn 4 |Tạm biệt! |Nhập sai lựa chọn thì báo không hợp lệ |

## 2. Luồng chương trình
- Tạo danh sách suất chiếu bằng make_shows()
- Hiện menu và nhận lựa chọn
- họn 1: nhập tiêu chí, gọi sort_shows() rồi in danh sách
- Chọn 2: nhập mã suất và số vé, gọi book() rồi báo kết quả
- Chọn 3: gọi still_open() để xem các suất còn vé
- Chọn 4: in lời chào và kết thúc chương trình
- Nếu nhập sai thì báo lỗi và quay lại menu
## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2
Tiêu chí 1: (giờ, phòng) -> (s[2], s[3])
Tiêu chí 2: (-ghế trống, giờ, phòng) -> (-s[4], s[2], s[3])
Tiêu chí 3: (tên phim, giờ) -> (s[1], s[2])
= Chạy tay tiêu chí 2: S02 (120 ghế) -> S05 (80 ghế) -> S03 (42 ghế, 09:15) -> S06 (42 ghế, 19:30, P1) -> S01 (42 ghế, 19:30, P3) -> S04 (0 ghế)

## 4. Vì sao reverse=True sai
reverse=True đảo ngược toàn bộ thứ tự tuple khiến giờ và phòng cũng bị sắp xếp giảm, bài yêu cầu chỉ ghế trống giảm còn giờ và phòng vẫn tăng nên dùng -s[4] trong khóa tuple

## 5. Big-O, sorted và list.sort()
- sorted() có độ phức tạp trung bình và xấu nhất là O(n log n) tạo list mới và giữ nguyên list gốc
- list.sort() cũng có độ phức tạp O(n log n) nhưng sắp xếp trực tiếp trên list ban đầu
- dùng sorted() vì cần trả về list mới không làm thay đổi danh sách suất chiếu ban đầu
- Khóa tuple giúp sắp xếp nhiều tiêu chí trong một lần gọi sorted()