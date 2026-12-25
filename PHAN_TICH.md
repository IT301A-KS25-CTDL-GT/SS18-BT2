# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

`keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]`, `len(keys) = 7`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | KH03 | 7 | `keys[mid] == target` -> trả về `3` ngay |

- **Kết quả mã hiện tại:** `3`.
- **Kết quả đúng phải là:** `1` (chỉ số đầu tiên của nhóm `"KH03"`).

## 2. Lỗi làm thiếu đơn

- **Dòng gây lỗi:** Khối `if keys[mid] == target: return mid` trong `insert_position`.
- **Trái với bước của giải thuật:** Trái với **B3** (không có nhánh dừng khi bằng nhau; khi `keys[mid] >= target` phải ghi `ket_qua = mid` rồi tiếp tục tìm bên trái với `hi = mid - 1`).
- **Vì sao `KH01` vẫn đúng:** `"KH01"` chỉ xuất hiện 1 lần tại chỉ số `0`, nên lần gặp đầu tiên cũng chính là vị trí chèn đầu tiên.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

`i = insert_position(keys, "KH07")` trả về `5`.

| Lần `while` | `i` | `keys[i]` | Hành động / Kết quả |
|---|---|---|---|
| 1 | 5 | `"KH07"` | Append `"GH10160"`, tăng `i` thành `6` |
| 2 | 6 | `"KH07"` | Append `"GH10194"`, tăng `i` thành `7` |
| 3 | 7 | *(lỗi)* | `keys[7]` vượt biên -> **`IndexError: list index out of range`** |

## 4. Lỗi IndexError và điều kiện while đúng

- **Vì sao chỉ xảy ra với khách có đơn ở cuối list:** Với khách ở giữa hoặc không có đơn, vòng lặp dừng khi gặp mã khách khác (`!= customer`) trước khi `i` chạm `len(keys)`. Khi khách có đơn ở cuối list, sau khi quét hết đơn cuối cùng, `i` tăng lên bằng `len(keys)` và `keys[i]` đọc ngoài phạm vi.
- **Điều kiện `while` đúng:**
  ```python
  while i < len(keys) and keys[i] == customer: