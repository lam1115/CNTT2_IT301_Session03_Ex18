# Phân tích và thiết kế: kế hoạch tiết kiệm góp tăng dần

## 1. Input / Output

| Hàm                | Đầu vào (kiểu dữ liệu)                            | Trả về khi hợp lệ                                                                 | Trả về trong các bẫy                                                                                          |
| ------------------ | ------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `savings_schedule` | `balance`, `goal`, `monthly`, `step` đều là `int` | Danh sách các tuple `(tháng, số dư cuối tháng)` từ tháng 1 đến tháng đạt mục tiêu | `[]` nếu đã đủ mục tiêu; `None` nếu không đạt trong 600 tháng                                                 |
| `months_needed`    | `balance`, `goal`, `monthly`, `step` đều là `int` | Số tháng cần thiết                                                                | `0` nếu đã đủ mục tiêu; `None` nếu không đạt trong 600 tháng                                                  |
| `plan_message`     | `balance`, `goal`, `monthly`, `step` đều là `int` | Chuỗi thông báo kế hoạch tiết kiệm                                                | `"Đã đủ mục tiêu."`, `"Không đạt mục tiêu trong 600 tháng, hãy tăng mức góp."` hoặc `"Dữ liệu không hợp lệ."` |

## 2. Ba câu hỏi kiểm tra; độ sâu call stack; hàm viết bằng vòng lặp

| Hàm                | Cơ sở                                          | Phần ghép                                                                    | Tiến về cơ sở                                                         | Độ sâu lớn nhất                  |
| ------------------ | ---------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------------------------------- |
| `savings_schedule` | `balance >= goal` hoặc `month == LIMIT_MONTHS` | Tính mức góp, cập nhật số dư, thêm `(month, current_balance)` vào `schedule` | Tăng `month` lên 1 và truyền `current_balance` sang lần gọi tiếp theo | Tối đa 600                       |
| `months_needed`    | `savings_schedule` trả về `[]` hoặc `None`     | Lấy `len(schedule)`                                                          | Không tự đệ quy, gọi lại `savings_schedule`                           | Tối đa 600 từ `savings_schedule` |
| `plan_message`     | `goal <= 0` hoặc `balance < 0`                 | Gọi `savings_schedule`, lấy kết quả và tạo thông báo                         | Không tự đệ quy, sử dụng kết quả của `savings_schedule`               | Tối đa 600 từ `savings_schedule` |

## 3. Đệ quy hay vòng lặp cho savings_schedule; giới hạn 600 tháng

Chọn đệ quy cho `savings_schedule` vì bài đang luyện về đệ quy. Mỗi lần gọi hàm tương ứng với một tháng.

Trạng thái cần truyền qua mỗi lần gọi là:

- `current_balance`: số dư hiện tại.
- `month`: tháng hiện tại.
- `schedule`: danh sách kết quả đã tạo.

Điều kiện dừng là:

```python
if current_balance >= goal:
    return schedule

if month == LIMIT_MONTHS:
    return None
```

Kiểm tra đạt mục tiêu trước khi kiểm tra tháng 600 để trường hợp đạt đúng ở tháng 600 vẫn được tính là thành công.

Nếu dùng vòng lặp thì bài toán cũng có thể giải được và không gặp giới hạn call stack. Tuy nhiên, với giới hạn 600 tháng, người làm bài chọn đệ quy để phù hợp với mục tiêu luyện tập của bài.

## 4. Chạy tay bẫy 2

Chạy tay trường hợp:

```python
savings_schedule(0, 1000000, -200000, 100000)
```

Công thức mức góp:

```text
contribution = monthly + (month - 1) * step
```

| Tháng | Mức góp | Có góp? | Số dư   |
| ----- | ------- | ------- | ------- |
| 1     | -200000 | Không   | 0       |
| 2     | -100000 | Không   | 0       |
| 3     | 0       | Không   | 0       |
| 4     | 100000  | Có      | 100000  |
| 5     | 200000  | Có      | 300000  |
| 6     | 300000  | Có      | 600000  |
| 7     | 400000  | Có      | 1000000 |

Khi kết thúc tháng 7, số dư đạt đúng `goal = 1000000` nên dừng.

Kết quả:

```python
[
    (1, 0),
    (2, 0),
    (3, 0),
    (4, 100000),
    (5, 300000),
    (6, 600000),
    (7, 1000000)
]
```

Điểm cần chú ý là mức góp nhỏ hơn hoặc bằng 0 không làm giảm số dư. Tháng đó vẫn được tính vào kế hoạch.

## 5. Độ phức tạp

| Hàm                | Thời gian | Bộ nhớ |
| ------------------ | --------- | ------ |
| `savings_schedule` | `O(n)`    | `O(n)` |
| `months_needed`    | `O(n)`    | `O(n)` |
| `plan_message`     | `O(n)`    | `O(n)` |

Trong đó `n` là số tháng thực tế được xử lý và `n <= 600`.

Với `savings_schedule`, mỗi tháng chỉ thực hiện một số phép tính và thêm một phần tử vào danh sách nên thời gian là `O(n)`.

Bộ nhớ là `O(n)` vì danh sách `schedule` lưu kết quả của từng tháng, đồng thời các lời gọi đệ quy cũng sử dụng call stack.

`months_needed` và `plan_message` sử dụng lại `savings_schedule`, nên không cần viết lại thuật toán.

## Nghiên cứu mở rộng

Giới hạn độ sâu đệ quy, rủi ro khi nâng giới hạn:

Python có giới hạn độ sâu đệ quy để tránh call stack phát triển quá lớn. Có thể kiểm tra giới hạn bằng `sys.getrecursionlimit()` và thay đổi bằng `sys.setrecursionlimit()`.

Nếu tăng giới hạn lên 5.000, chương trình có thể xử lý số lần gọi đệ quy lớn hơn, nhưng không có nghĩa là có thể tăng tùy ý. Đệ quy quá sâu vẫn có thể làm chương trình tốn nhiều bộ nhớ hoặc gây lỗi khi call stack quá lớn.

| Giới hạn | Độ sâu chạy được                              |
| -------- | --------------------------------------------- |
| mặc định | Theo kết quả thực tế khi chạy `nghien_cuu.py` |
| 5.000    | Theo kết quả thực tế khi chạy `nghien_cuu.py` |

Phiên bản Python:

Điền theo phiên bản Python đang sử dụng khi thực hiện phần nghiên cứu.

Đề xuất khi nâng lên 5.000 tháng:

Nếu bài toán thực tế cần xử lý đến 5.000 tháng, nên ưu tiên dùng vòng lặp thay vì đệ quy. Vòng lặp không phụ thuộc vào giới hạn recursion limit và không tạo ra hàng nghìn stack frame.

Nguồn đã đọc:

1. Python Documentation – `sys.getrecursionlimit()` và `sys.setrecursionlimit()`.
2. Python Documentation – Recursive calls và giới hạn stack.
