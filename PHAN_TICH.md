# phân tích và thiết kế mẫu in sapo

## 1 input và output

| chức năng | dữ liệu nhập | kết quả khi hợp lệ | thông báo trong các bẫy |
|---|---|---|---|
| 1 xem các mẫu in | chọn số 1 ở menu chính | in danh sách mẫu đánh số từ 1 | không có bẫy nhập liệu chỉ in lại các mẫu đang có |
| 2 thêm mẫu in | chọn 2 rồi nhập chuỗi mẫu in | cắt khoảng trắng hai đầu rồi thêm vào danh sách và báo đã thêm mẫu thứ mấy | bẫy 1 đúng số lượng sai thứ tự báo lỗi vị trí ngoặc đóng không khớp với ngoặc mở bẫy 2 ngoặc trong nháy kép thì hợp lệ còn thiếu nháy đóng báo lỗi vị trí dấu nháy kép chưa được đóng bẫy 3 nhiều lỗi thì chỉ báo lỗi đầu tiên gặp từ trái sang phải bẫy 4 còn nhiều ngoặc mở thì báo ngoặc mở gần cuối nhất chưa được đóng bẫy 5 mẫu rỗng hoặc dài hơn 200 ký tự báo lỗi mẫu in phải có từ 1 đến 200 ký tự |
| 3 kiểm tra một mẫu | chọn 3 rồi chọn cách 1 hoặc 2 rồi nhập chuỗi mẫu | cách 1 in hợp lệ hoặc không hợp lệ còn cách 2 in hợp lệ nếu đúng hoặc in chi tiết lỗi đầu tiên | bẫy 1 2 3 4 ở cách 1 đều in không hợp lệ còn ở cách 2 in đúng thông báo lỗi đầu tiên kèm vị trí bẫy 5 nhập menu phụ khác 1 và 2 thì báo lựa chọn không hợp lệ |
| 4 thoát | chọn số 4 ở menu chính | in đã lưu các mẫu in tạm biệt rồi dừng chương trình | nhập khác 1 đến 4 ở menu chính thì báo lựa chọn không hợp lệ vui lòng nhập số từ 1 đến 4 và quay lại menu |

## 2 luồng chương trình

- khởi tạo danh sách mẫu ban đầu bằng hàm `make_templates`
- lặp vô hạn in menu chính và đọc lựa chọn của người dùng
- nếu chọn 1 thì duyệt danh sách và in từng mẫu theo thứ tự
- nếu chọn 2 thì đọc mẫu mới rồi gọi `add_template` để làm sạch và kiểm tra nếu hợp lệ thì thêm vào danh sách còn lỗi thì bắt `ValueError` và in dòng lỗi
- nếu chọn 3 thì in menu phụ chọn 1 hoặc 2 nếu chọn sai thì báo lựa chọn không hợp lệ và quay lại menu chính nếu chọn đúng thì đọc mẫu cần kiểm tra rồi gọi `is_balanced` hoặc `check_template` để in kết quả
- nếu chọn 4 thì in lời chào tạm biệt và thoát vòng lặp
- nếu nhập ngoài 1 đến 4 thì báo nhập lại từ 1 đến 4 và tiếp tục vòng lặp

## 3 chạy tay check_template

| mẫu | ký tự và vị trí | ngăn xếp từ đáy lên đỉnh | kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` ở vị trí 6 | `(` tại 6 | đẩy ngoặc mở vào ngăn xếp |
| `Giảm (10%]` | `]` ở vị trí 10 | rỗng sau khi pop `(` tại 6 | `]` không khớp với `(` ở vị trí 6 nên dừng ngay và báo vị trí 10 dấu `]` không khớp với `(` ở vị trí 6 |
| `([)]` | `(` ở vị trí 1 | `(` tại 1 | đẩy ngoặc mở vào ngăn xếp |
| `([)]` | `[` ở vị trí 2 | `(` tại 1 rồi `[` tại 2 | đẩy ngoặc mở vào ngăn xếp |
| `([)]` | `)` ở vị trí 3 | còn `(` tại 1 sau khi pop `[` tại 2 | `)` không khớp với `[` ở vị trí 2 nên dừng ngay và báo vị trí 3 dấu `)` không khớp với `[` ở vị trí 2 |

## 4 big o và bộ nhớ

- chỉ đếm số ngoặc mở và đóng là không đủ vì nó bỏ sót trường hợp đủ số lượng nhưng sai thứ tự lồng nhau như `([)]` hoặc đóng trước khi mở như `)(` và không biết vị trí lỗi nằm ở đâu
- độ phức tạp thời gian là `O(n)` với `n` là độ dài chuỗi mẫu vì thuật toán chỉ duyệt qua từng ký tự đúng một lần và mỗi thao tác `push` `pop` `is_empty` trên `LinkedStack` đều tốn `O(1)`
- bộ nhớ ngăn xếp tốn nhiều nhất là `O(n)` khi toàn bộ chuỗi đều là các dấu ngoặc mở liên tiếp ví dụ như `((([[{{{` vì lúc đó mọi ký tự đều được đẩy vào ngăn xếp mà chưa có dấu đóng nào để lấy ra
