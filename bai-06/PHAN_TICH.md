# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

Vì sao `largest([])` gây `IndexError`:
Trong mã cũ chỉ kiểm tra cơ sở `if len(transactions) == 1:`. Khi truyền list rỗng `[]` (`len == 0`), điều kiện này sai nên chương trình đi tiếp xuống dòng `if transactions[0] > largest(transactions[1:]):` và cố lấy `transactions[0]` của list rỗng, dẫn tới lỗi `IndexError: list index out of range`.

Cách sửa trường hợp cơ sở: thêm kiểm tra list rỗng ngay trước nhánh một phần tử:
```python
if len(transactions) == 0:
    return None
if len(transactions) == 1:
    return transactions[0]
```
Khi đó list rỗng trả về `None`, còn list 1 phần tử vẫn đi vào nhánh `len == 1` và trả về `transactions[0]`.

## 2. Cây lời gọi

Với `[1, 2, 3]` (tăng dần):
```text
largest([1, 2, 3])
├── largest([2, 3])          (trong if 1 > ...)
│   ├── largest([3]) -> 3    (trong if 2 > ...)
│   └── largest([3]) -> 3    (ở return vì 2 > 3 sai)
└── largest([2, 3])          (ở return vì 1 > 3 sai)
    ├── largest([3]) -> 3
    └── largest([3]) -> 3
```

Với `[3, 2, 1]` (giảm dần):
```text
largest([3, 2, 1])
└── largest([2, 1])          (trong if 3 > ...)
    └── largest([1]) -> 1    (2 > 1 đúng nên trả 2 ngay; 3 > 2 đúng nên trả 3 ngay)
```

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
|---|---|
| 10 | 1023 |
| 15 | 32767 |
| 20 | 1048575 |

Vì sao list giảm dần nhanh:
Với list giảm dần, phần tử đầu `transactions[0]` luôn lớn hơn giá trị lớn nhất của phần còn lại nên điều kiện `if transactions[0] > largest(transactions[1:]):` luôn đúng và hàm `return transactions[0]` ngay, không bao giờ gọi lại `largest(transactions[1:])` lần thứ hai ở dòng cuối. Nhờ vậy mỗi tầng chỉ gọi đệ quy 1 lần (tổng chỉ có `n` lời gọi). Ngược lại, ở list tăng dần điều kiện `if` luôn sai nên tầng nào cũng gọi đệ quy 2 lần, khiến số lời gọi bùng nổ theo `2^n - 1` (với `n = 30` là hơn 1 tỷ lời gọi nên chương trình bị treo).

## 4. Phần ghép mới; số lời gọi; Big-O

Lưu kết quả gọi đệ quy vào một biến để mỗi tầng chỉ gọi đúng 1 lần:
```python
rest_largest = largest(transactions[1:])
if transactions[0] > rest_largest:
    return transactions[0]
return rest_largest
```

- Số lời gọi sau khi sửa: với list dài `n` (`n >= 1`), hàm đi thẳng từ độ dài `n` xuống `1` nên tổng cộng đúng **n lời gọi** (gọi đệ quy thêm `n - 1` lần; với list rỗng là 1 lời gọi).
- Big-O thời gian: nếu tính theo số lời gọi đệ quy thì giảm từ `O(2^n)` xuống **O(n)**; nếu tính cả chi phí sao chép lát cắt `transactions[1:]` ở mỗi tầng (mục 5) thì tổng thời gian thực tế là **O(n^2)**.

## 5. Chi phí sao chép lát cắt

- Ở tầng đầu (list dài `n`), lát cắt `transactions[1:]` dài `n - 1`; tầng tiếp theo dài `n - 2`; ...; tầng cuối trước cơ sở (list dài 2) tạo lát cắt dài `1`.
- Tổng số phần tử được sao chép với list dài `n`: `(n - 1) + (n - 2) + ... + 1 = n * (n - 1) / 2` (cỡ `n^2 / 2`).
- Ảnh hưởng khi `n` chỉ vài trăm: hầu như không ảnh hưởng nhiều. Ví dụ `n = 300` chỉ sao chép khoảng `44.850` phần tử, Python cắt list chạy rất nhanh (chưa tới 1 ms) và độ sâu đệ quy 300 vẫn nằm dưới giới hạn mặc định 1.000 của Python. Chỉ khi `n` lên tới vài nghìn thì chi phí `O(n^2)` mới rõ rệt và sẽ gặp `RecursionError`.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | None | None |
| `[75000]` | 75000 | 75000 |
| `[10000, 20000, ..., 300000]` (30 số tăng dần) | 300000 | 300000 |
| `[150000, 500000, 300000, 500000]` | 500000 | 500000 |
