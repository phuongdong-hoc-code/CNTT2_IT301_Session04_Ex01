# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lịch sử và điểm** | Không cần nhập thêm dữ liệu (sử dụng danh sách `bills` hiện tại). | In từng hóa đơn dạng `<stt>. <số tiền>đ` và dòng cuối: `Điểm: <p> - Hạng: <hạng>`. | - **Danh sách rỗng:** `Chưa có hóa đơn nào.`<br>- **Hóa đơn `< 10.000đ`:** được `0` điểm; đúng `10.000đ` được `1` điểm. |
| **2. Thêm hóa đơn** | `amount_text` (`str` chuyển thành `int` từ `1000` đến `5000000`). | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` *(thêm vào cuối danh sách `bills`)*. | - **Ngoài khoảng `[1.000, 5.000.000]`** (vd `500`, `5000001`), **số âm** (`-1000`), **số thực** (`12.5`), **chữ/rỗng** (`abc`, `""`):<br>`Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` *(danh sách giữ nguyên)*. |
| **3. Đếm hóa đơn lớn** | `threshold` (`str` chuyển thành `int > 0`). | `Có <k> hóa đơn từ <ngưỡng> trở lên.` *(hóa đơn bằng ngưỡng vẫn tính)*. | - **Ngưỡng `<= 0`**, **số thực**, **chữ/rỗng**:<br>`Lỗi: Ngưỡng phải là số nguyên dương`<br>- **Lịch sử rỗng:** trả về `0` hóa đơn. |
| **4. Hóa đơn lớn nhất** | Không cần nhập thêm dữ liệu (sử dụng danh sách `bills` hiện tại). | `Hóa đơn lớn nhất: <tiền>` | - **Danh sách rỗng:** hàm `largest([])` trả `None`, màn hình in `Chưa có hóa đơn nào.` |
| **Menu chính** | `choice` (`str` từ `"1"` đến `"5"`). | Gọi chức năng tương ứng; chọn `"5"` in `Cảm ơn quý khách. Hẹn gặp lại!` và thoát. | - **Lựa chọn ngoài `1-5`**, **chữ** (`x`), **Enter rỗng**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại. |

## 2. Luồng chương trình

```text
BẮT ĐẦU
  Khởi tạo bills = make_bills()
  LẶP VÔ HẠN:
    In menu chính (1 -> 5)
    Đọc chuỗi choice từ bàn phím, loại bỏ khoảng trắng hai đầu
    NẾU choice == "1":
      Nếu bills rỗng -> In "Chưa có hóa đơn nào."
      Ngược lại -> Duyệt in từng hóa đơn kèm số thứ tự; tính tổng điểm bằng đệ quy total_points(bills) và in "Điểm: <p> - Hạng: <tier(p)>"
    NGƯỢC LẠI NẾU choice == "2":
      Nhập amount_text
      Thử gọi add_bill(bills, amount_text):
        - Kiểm tra chuỗi số nguyên trong [1000, 5000000]; nếu sai -> báo ValueError
        - Thêm vào cuối bills, tính điểm mới và in "Đã thêm hóa đơn <tiền>. Điểm mới: <p>."
      Nếu bắt được ValueError -> In "Lỗi: <thông báo>"
    NGƯỢC LẠI NẾU choice == "3":
      Nhập ngưỡng raw_threshold
      Nếu không phải số nguyên dương (> 0) -> In "Lỗi: Ngưỡng phải là số nguyên dương"
      Ngược lại -> Gọi đệ quy count_big(bills, threshold) và in "Có <k> hóa đơn từ <ngưỡng> trở lên."
    NGƯỢC LẠI NẾU choice == "4":
      Gọi đệ quy largest(bills)
      Nếu kết quả là None -> In "Chưa có hóa đơn nào."
      Ngược lại -> In "Hóa đơn lớn nhất: <tiền>"
    NGƯỢC LẠI NẾU choice == "5":
      In "Cảm ơn quý khách. Hẹn gặp lại!"
      THOÁT VÒNG LẶP
    NGƯỢC LẠI:
      In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
KẾT THÚC
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | `bills` rỗng (`not bills`) $
ightarrow$ trả về `0`. | `(bills[0] // 10000) + total_points(bills[1:])` | Mỗi lần gọi đệ quy, danh sách con `bills[1:]` giảm đi đúng 1 phần tử đầu tiên. Sau $n$ lần gọi, danh sách chắc chắn trở thành rỗng và chạm trường hợp cơ sở. |
| `count_big(bills, threshold)` | `bills` rỗng (`not bills`) $
ightarrow$ trả về `0`. | `(1 if bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Kích thước danh sách giảm đều 1 phần tử sau mỗi lời gọi (`len(bills[1:]) == len(bills) - 1`), nên sau hữu hạn bước sẽ tiến về danh sách rỗng `[]` và dừng. |
| `largest(bills)` | - `bills` rỗng $
ightarrow$ trả về `None`.<br>- `len(bills) == 1` $
ightarrow$ trả về `bills[0]`. | Gọi `rest_largest = largest(bills[1:])`, sau đó so sánh và trả về giá trị lớn hơn giữa `bills[0]` và `rest_largest`. | Với danh sách có $n \ge 1$ phần tử, mỗi bước đệ quy cắt bỏ 1 phần tử đầu, giảm độ dài về $n - 1, n - 2, \dots, 1$, chắc chắn chạm trường hợp cơ sở `len(bills) == 1` để dừng. |

**Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:**

```text
total_points([45000, 120000, 59000])
  = (45000 // 10000) + total_points([120000, 59000])
  = 4 + ((120000 // 10000) + total_points([59000]))
  = 4 + (12 + ((59000 // 10000) + total_points([])))
  = 4 + (12 + (5 + 0))
  = 4 + (12 + 5)
  = 4 + 17
  = 21
```

## 4. Hội viên có 5.000 hóa đơn

* **Chuyện gì xảy ra:** Chương trình sẽ dừng đột ngột và ném ngoại lệ **`RecursionError: maximum recursion depth exceeded`**.
* **Vì sao:**
  1. Mỗi lần gọi đệ quy trên danh sách có độ dài $n$, Python phải tạo và đẩy một khung ngăn xếp (**stack frame**) mới vào **Call Stack** để lưu trạng thái biến cục bộ và địa chỉ trả về cho đến khi chạm trường hợp cơ sở. Với $5.000$ hóa đơn, các hàm này cần tạo lồng nhau khoảng **$5.001$ stack frame** cùng lúc.
  2. Mặc định trong Python, giới hạn độ sâu đệ quy tối đa (`sys.getrecursionlimit()`) là **$1.000$** (trừ đi vài frame khởi động của chương trình thì chỉ gọi lồng nhau được khoảng ~$995$ lần) nhằm bảo vệ bộ nhớ không bị tràn ngăn xếp (**Stack Overflow**). Khi vượt ngưỡng $1.000$, trình thông dịch lập tức ngắt thực thi bằng `RecursionError`.
