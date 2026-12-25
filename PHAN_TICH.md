# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay `insert_position(keys, "KH03")`, mã hiện tại

`keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]` (`len = 7`).

| Vòng | `lo` | `hi` | `mid` | `keys[mid]` | `ket_qua` | Quyết định |
|---|---|---|---|---|---|---|
| 1 | `0` | `6` | `3` | `"KH03"` | `7` | `keys[3] == "KH03"` $\rightarrow$ **`return 3` ngay lập tức** |

- Mã hiện tại trả về **`3`** (đơn cuối của `KH03`, tức `"GH10088"`).
- Kết quả đúng phải là **`1`** (đơn đầu tiên của `KH03`, tức `"GH10047"`).

## 2. Lỗi làm thiếu đơn

- **Dòng lỗi:** Nhánh dừng sớm `if keys[mid] == target: return mid` (và điều kiện sau đó chỉ là `>` thay vì `>=`).
- **Trái với bước nào:** Trái với **B3** (*"`keys[mid] >= target` thì ghi `ket_qua = mid` rồi tìm tiếp bên trái, `hi = mid - 1`. Không có nhánh dừng khi bằng nhau."*).
- **Vì sao tra `KH01` vẫn đúng:** `KH01` chỉ có **1 đơn duy nhất** trong `orders`, nên vị trí tìm được dù dừng ngay vẫn chính là vị trí đầu tiên của `KH01`.

## 3. Chạy tay `orders_of(orders, "KH07")`, mã hiện tại

`insert_position(keys, "KH07")` trả về `5` (chỉ số của `"KH07"` đầu tiên).

| Vòng `while` | `i` | `keys[i]` | Kết quả |
|---|---|---|---|
| 1 | `5` | `"KH07"` | Thêm `"GH10160"`, tăng `i = 6` |
| 2 | `6` | `"KH07"` | Thêm `"GH10194"`, tăng `i = 7` |
| 3 | `7` | `keys[7]` | **`IndexError: list index out of range`** (vì `len(keys) == 7`) |

Lần đọc gây lỗi là ở **vòng 3 (`i = 7`)**.

## 4. Lỗi `IndexError` và điều kiện `while` đúng

- **Vì sao `IndexError` chỉ xảy ra với khách có đơn ở cuối list (hoặc khi `target` lớn hơn mọi mã / list rỗng):** Khi đi sang phải hết nhóm đơn của khách cuối cùng (hoặc ngay từ đầu nếu `insert_position` trả về `len(keys)`), chỉ số `i` chạm tới `len(keys)` — không còn phần tử nào có mã khác để làm điều kiện `keys[i] == customer` trả `False` mà dừng lại.
- **Điều kiện `while` đúng:**
  ```python
  while i < len(keys) and keys[i] == customer:
  ```
- **Vì sao thứ tự hai vế quan trọng:** Python đánh giá `and` theo cơ chế **ngắn mạch (short-circuit)** từ trái sang phải. Phải kiểm tra `i < len(keys)` **trước**; khi `i == len(keys)`, vế trái là `False` nên Python dừng ngay và không đọc `keys[i]`. Nếu đảo ngược thành `keys[i] == customer and i < len(keys)`, Python sẽ đọc `keys[len(keys)]` trước và vẫn ném `IndexError`.

## 5. Chạy tay bản đã sửa (`insert_position(keys, "KH03")`)

| Vòng | `lo` | `hi` | `mid` | `keys[mid]` | `ket_qua` | Quyết định |
|---|---|---|---|---|---|---|
| 1 | `0` | `6` | `3` | `"KH03"` | `3` | `keys[3] >= "KH03"` $\rightarrow$ `ket_qua = 3`, `hi = 2` |
| 2 | `0` | `2` | `1` | `"KH03"` | `1` | `keys[1] >= "KH03"` $\rightarrow$ `ket_qua = 1`, `hi = 0` |
| 3 | `0` | `0` | `0` | `"KH01"` | `1` | `keys[0] < "KH03"` $\rightarrow$ `lo = 1` |

`lo = 1 > hi = 0` $\rightarrow$ dừng và trả về **`ket_qua = 1`**. Sau đó `orders_of` duyệt `i = 1, 2, 3` và trả về **`['GH10047', 'GH10052', 'GH10088']`**.

## 6. Số bước của `orders_of`

Với $n$ đơn và khách có $k$ đơn:
- Riêng bước tìm `insert_position(keys, customer)` tốn **$O(\log n)$** bước; bước thu thập $k$ đơn của khách tốn **$O(k)$** bước. (Lưu ý: dòng `keys = [o[0] for o in orders]` trong hàm có sẵn tốn **$O(n)$** để tạo list khóa; nếu list `keys` được duy trì sẵn từ bên ngoài thì toàn bộ `orders_of` chỉ tốn **$O(\log n + k)$**).
- **So với duyệt cả list:** Khi $k \ll n$ và đã có `keys`, tìm kiếm nhị phân + đi sang phải ($O(\log n + k)$) nhanh hơn rất nhiều so với duyệt tuyến tính cả $n$ đơn ($O(n)$).

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Dùng hai lần tìm kiếm nhị phân biên:
1. **`left = insert_position(keys, customer)`**: chỉ số đầu tiên có `keys[i] >= customer` (tương đương `bisect_left`).
2. **`right = first_greater(keys, customer)`**: chỉ số đầu tiên có `keys[i] > customer` (tương đương `bisect_right`).

**Công thức số đơn của khách:**
$$\text{số đơn} = \text{right} - \text{left}$$
Tổng chi phí chỉ là **$O(\log n)$**, không cần duyệt qua từng đơn của khách.

## 8. Bộ dữ liệu thử

| Trường hợp | Dữ liệu (`orders`, `customer`) | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| List rỗng | `[]`, `"KH01"` | `[]` | `[]` |
| Khách nhỏ hơn mọi mã | `ORDERS` (7 đơn), `"KH00"` | `[]` | `[]` |
| Khách lớn hơn mọi mã | `ORDERS` (7 đơn), `"KH99"` | `[]` | `[]` |
| Khách nhiều đơn ở giữa | `ORDERS` (7 đơn), `"KH03"` | `["GH10047", "GH10052", "GH10088"]` | `["GH10047", "GH10052", "GH10088"]` |
| Khách nhiều đơn ở cuối | `ORDERS` (7 đơn), `"KH07"` | `["GH10160", "GH10194"]` | `["GH10160", "GH10194"]` |
