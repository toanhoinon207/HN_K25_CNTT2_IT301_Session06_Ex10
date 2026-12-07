# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | capacity: `int` | Khởi tạo hàng đợi với sức chứa cố định | `capacity <= 0` hoặc không phải số nguyên: báo `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | code: `str` | True nếu thêm thành công | False nếu hàng đầy, không thay đổi dữ liệu |
| `dequeue()` | Không | Mã đơn ở đầu hàng | None nếu hàng rỗng |
| `peek()` | Không | Mã đơn ở đầu hàng, không xóa đơn | `None` nếu hàng rỗng |
| `size()` | Không | Số đơn đang chờ | Trả về `0` nếu hàng rỗng |
| `is_full()` | Không | `True` nếu hàng đầy, ngược lại `False` | Trả về `False` nếu hàng rỗng |
| `to_list()` | Không | Danh sách các mã đơn theo thứ tự từ đầu đến cuối hàng | Trả về `[]` nếu hàng rỗng |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Ban đầu | `[None, None, None]` | 0 | 0 |
| Thêm A, B, C | `[A, B, C]` | 0 | 3 |
| Lấy A | `[None, B, C]` | 1 | 2 |
| Lấy B | `[None, None, C]` | 2 | 1 |
| Thêm D | `[D, None, C]` | 2 | 2 |
| Thêm E | `[D, E, C]` | 2 | 3 |

## 3. Công thức ô ghi và ô đầu hàng

**Công thức xác định ô ghi đơn mới:** `rear = (front + size) % capacity`

**Công thức cập nhật sau khi thêm đơn:** `rear = (rear + 1) % capacity` `size += 1`

**Công thức cập nhật sau khi lấy đơn:** `data[front] = None` `front = (front + 1) % capacity` `size -= 1`

## 4. So với list và pop(0)

| Tiêu chí | List và `pop(0)` | Circular Queue |
|---|---|---|
| Thêm đơn | O(1) trung bình | O(1) |
| Lấy đơn | O(n) | O(1) |
| Dịch chuyển phần tử | Có | Không |
| Bộ nhớ | Có thể tự mở rộng | Cố định |
| Khi đầy | Có thể tự mở rộng | Từ chối đơn mới |

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Capacity = 0 | Báo `ValueError("Sức chứa phải là số nguyên dương")` | PASSED |
| Capacity = 2, thêm A, B, C | `[True, True, False]` | PASSED |
| Capacity = 3, thêm A, B, C, lấy A, B, thêm D, E | `to_list() = [C, D, E]` | PASSED |
| Capacity = 1, thêm A, lấy A, thêm B | `A`, sau đó `B` | PASSED |
| Capacity = 2, thêm A, B, lấy hết | `_data = [None, None]`, `size = 0` | PASSED |
| Capacity = 50, thêm 200.000 đơn và lấy 199.960 đơn | Đã nấu 199.960 đơn, còn 40 đơn, đầu hàng là `GF199960` | PASSED |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue()` | O(1) | O(1) |
| `dequeue()` | O(1) | O(1) |
| `peek()` | O(1) | O(1) |
| `size()` | O(1) | O(1) |
| `is_full()` | O(1) | O(1) |
| `to_list()` | O(n) | O(n) |