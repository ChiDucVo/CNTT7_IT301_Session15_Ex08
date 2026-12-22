# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Chạy mã cũ trên `[75, 99, 99, 129, 149]` (`len = 5`):

| `k` | Cặp | Kết quả so sánh (`prices[k] >= prices[k + 1]`) |
|---|---|---|
| `0` | `(75, 99)` | `False` (`count = 0`) |
| `1` | `(99, 99)` | `True` (`count = 1` — sai vì giá bằng nhau!) |
| `2` | `(99, 129)` | `False` (`count = 1`) |
| `3` | `(129, 149)` | `False` (`count = 1`) |
| `4` | `(prices[4], prices[5])` | **Lỗi `IndexError: list index out of range`** (vì `k + 1 = 5` vượt độ dài `5`) |

Lỗi `IndexError` xảy ra tại **`k = 4`** (`len(prices) - 1`).

## 2. Lỗi với giá bằng nhau

- Nếu chỉ sửa `range(len(prices) - 1)` nhưng giữ nguyên `prices[k] >= prices[k + 1]`, list `[75, 99, 99, 129, 149]` sẽ đếm sai thành **`1` cặp lệch** (tại cặp `99 >= 99`) và nhận gợi ý sai **`"Gần xếp xong: Insertion sort"`** thay vì `"Đã xếp: không cần xếp"`.
- Dòng gây ra là `if prices[k] >= prices[k + 1]:` (cần sửa thành `>`).

## 3. Lỗi với list một phần tử

- Với `[120]` (`len = 1`): `bad = 0` và `len(prices) - 1 = 0`.
- Vì nhánh `if bad == len(prices) - 1:` đứng trước `if bad == 0:`, điều kiện `0 == 0` đúng trước nên `choose_algorithm([120])` trả nhầm `"Xếp ngược: đảo list"`.
- **Cách sửa không cần `if len(prices) <= 1:` riêng:** Đảo nhánh **`if bad == 0:` lên kiểm tra đầu tiên**, trước `if bad == len(prices) - 1:`. Khi đó cả `[]` (`bad == 0`) lẫn `[120]` (`bad == 0`) đều trả `"Đã xếp: không cần xếp"`.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có **3 lỗi** trong mã khởi đầu:

| Lỗi | Dòng | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| 1. `range(len(prices))` vượt chỉ số cuối | `for k in range(len(prices)):` | `[120]` (1 phần tử — hoặc list bất kỳ khác rỗng) |
| 2. So `>=` thay vì `>` làm tính nhầm giá bằng nhau | `if prices[k] >= prices[k + 1]:` | `[5, 5]` (2 phần tử bằng nhau) |
| 3. Kiểm tra `bad == len(prices) - 1` trước `bad == 0` | `if bad == len(prices) - 1:` | `[120]` (1 phần tử) |

## 5. List xếp ngược

- List xếp ngược (giảm chặt) có `n` phần tử có **`n - 1`** cặp lệch (mọi cặp kề nhau đều thỏa `prices[k] > prices[k + 1]`).
- Với `n = 1.000`, Bubble sort phải chạy tới `n(n - 1) / 2 = 1.000 × 999 / 2 = 499.500` phép so sánh (và rất nhiều lần hoán đổi `O(n²)`), trong khi chỉ cần **đảo ngược list một lượt (`O(n)`)** với `500` lần hoán đổi hai đầu là xếp xong hoàn toàn.

## 6. Chi phí đo trước

- `count_out_of_order(prices)` chỉ duyệt một lượt hết list gồm **`n - 1` phép so sánh** (`O(n)`).
- Với list gần xếp xong (1–2 phần tử lệch nhẹ) hoặc đã xếp sẵn, Insertion sort chỉ tốn cỡ `n` phép so sánh (`O(n)`), nhưng với list xáo trộn thì Insertion sort lại tốn tới `~n² / 4` đến `n² / 2` (`O(n²)`). Do đó chi phí `n - 1` phép so sánh để phân loại dữ liệu là **rất nhỏ và hoàn toàn xứng đáng** nhằm tránh chạy thuật toán `O(n²)` trên dữ liệu xáo trộn hoặc chạy sắp xếp dư thừa trên list đã xếp / xếp ngược.

## 7. Một cặp lệch mà vẫn tốn nhiều

- Ví dụ list có `n = 6` và đúng **1 cặp lệch** (`50 > 5`): `[10, 20, 30, 40, 50, 5]`.
- Khi chạy Insertion sort: `4` lượt đầu (`i = 1..4`) tốn `1 + 1 + 1 + 1 = 4` phép so sánh; nhưng ở lượt cuối (`i = 5`), giá trị `5` phải so sánh và dịch qua toàn bộ `5` phần tử đứng trước (`50, 40, 30, 20, 10`) → riêng lượt cuối tốn `5` phép so sánh, tổng cộng **`9` phép so sánh** (tổng quát với `n` phần tử kiểu này tốn `2n - 3` phép so sánh; nếu có `2` phần tử nhỏ ở cuối thì số phép so sánh gần `3n`).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` (rỗng) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[120]` (1 phần tử) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[20, 20]` (2 phần tử bằng nhau) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[20, 10]` (2 phần tử giảm dần) | `1 \| Xếp ngược: đảo list` | `1 \| Xếp ngược: đảo list` |
| `[75, 99, 99, 129, 149]` (có giá trùng đã xếp) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[259, 99, 389, 149, 459, 129]` (xáo trộn) | `3 \| Xáo trộn: sorted()` | `3 \| Xáo trộn: sorted()` |
