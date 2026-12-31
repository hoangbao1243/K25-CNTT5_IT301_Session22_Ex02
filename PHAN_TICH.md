# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số chuyến từng giờ | Không nhập thêm | Từng dòng `<giờ>h: <số> chuyến`, cuối cùng `Có <n> giờ` | List gốc giữ nguyên sau mọi thao tác |
| 2. Khung giờ đông nhất | `k` (str số nguyên `1..n`) | `Đông nhất: <s>h-<e>h, <tổng> chuyến` | Bằng nhau chọn khung sớm nhất (`k = 1` chọn `8h-8h`)<br>`k` sai -> `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` |
| 3. Khung giờ vắng nhất | `k` (str số nguyên `1..n`) | `Vắng nhất: <s>h-<e>h, <tổng> chuyến` | Bằng nhau chọn khung sớm nhất<br>`k` sai -> `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` |
| 4. Trung bình trượt | `k` (str số nguyên `1..n`) | `Trung bình trượt <k> giờ (<m> khung): <giá trị 1 chữ số thập phân>` | `k = 1` cho `n` khung; `k = n` cho `1` khung `0h-23h`<br>`k` sai -> `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` |
| 5. Thoát | Chọn `5` (str) | `Tạm biệt!` và dừng | Chọn ngoài `1-5` -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `trips = make_trips()`.
2. Lặp vô hạn: gọi `show_menu()` và đọc lựa chọn `choice`.
3. Xử lý theo `choice`:
   - `1`: duyệt `enumerate(trips)` in từng giờ và tổng số giờ.
   - `2`: kiểm tra `k` qua `check_window(..., len(trips))`, gọi `busiest(trips, k)` và in qua `span(start, k)`.
   - `3`: kiểm tra `k` qua `check_window`, gọi `quietest(trips, k)` và in qua `span(start, k)`.
   - `4`: kiểm tra `k` qua `check_window`, gọi `moving_average(trips, k)` và in các giá trị làm tròn 1 chữ số thập phân.
   - `5`: in `Tạm biệt!` và thoát vòng lặp.
   - Khác `1-5`: báo lựa chọn không hợp lệ.
4. Bắt `ValueError` ở ngoài khối điều hướng để in `Lỗi: <thông báo>` mà chương trình không dừng.

## 3. Các bước, lưu đồ của window_sums; chạy tay k = 3

### Các bước
- **B1:** Nếu `k <= 0` hoặc `k > len(trips)`, trả về `[]`.
- **B2:** Tính tổng `k` giờ đầu tiên `total = sum(trips[:k])`, khởi tạo `sums = [total]`.
- **B3:** Với `i` chạy từ `k` đến `len(trips) - 1`: cập nhật `total += trips[i] - trips[i - k]`.
- **B4:** Thêm `total` vào `sums`; hết vòng lặp trả về `sums`.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu window_sums]) --> B{"k <= 0 hoặc k > len(trips) ?"}
    B -- Đúng --> C(["Trả về []"])
    B -- Sai --> D["total = sum(trips[:k])<br/>sums = [total], i = k"]
    D --> E{"i < len(trips) ?"}
    E -- Sai --> F(["Trả về sums"])
    E -- Đúng --> G["total += trips[i] - trips[i - k]<br/>sums.append(total)<br/>i += 1"]
    G --> E
```

### Chạy tay với `k = 3` cho 5 khung đầu (`[40, 25, 15, 10, 20, 60, 180, ...]`)

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---|
| `0h-2h` | (tính 3 giờ đầu `40 + 25 + 15`) | - | `80` |
| `1h-3h` | `3h` (`10`) | `0h` (`40`) | `80 + 10 - 40 = 50` |
| `2h-4h` | `4h` (`20`) | `1h` (`25`) | `50 + 20 - 25 = 45` |
| `3h-5h` | `5h` (`60`) | `2h` (`15`) | `45 + 60 - 15 = 90` |
| `4h-6h` | `6h` (`180`) | `3h` (`10`) | `90 + 180 - 10 = 260` |

## 4. Số khung; dấu so sánh trong busiest

- **Số khung:** với `n` giờ và khung `k` giờ (`1 <= k <= n`), giờ bắt đầu chạy từ `0` đến `n - k` nên có tất cả **`n - k + 1` khung**. Khi `k > n`, tổng số giờ hiện có không đủ dài để ghép thành dù chỉ một khung `k` giờ nên trả về `[]`.
- **Dấu so sánh trong `busiest`:** phải dùng dấu **`>`** (chỉ cập nhật khi gặp tổng lớn hơn hẳn) để giữ khung sớm nhất khi bằng nhau. Nếu dùng `>=`, mỗi lần gặp khung bằng tổng lớn nhất hiện tại hàm sẽ ghi đè sang khung mới (ví dụ `k = 1`, giờ 8 và giờ 18 cùng `510` chuyến: dùng `>` giữ lại `8h-8h`, còn `>=` sẽ đè thành `18h-18h`).

## 5. Số phép cộng và Big-O

Với `n = 300.000` giờ và `k = 100.000` (có `200.001` khung):
- **Bản cũ (cộng lại từng khung):** mỗi khung mất `99.999` phép cộng → tổng khoảng $200{,}001 \times 99{,}999 \approx 2{,}0 \times 10^{10}$ (~20 tỷ phép cộng); thời gian **$O(n \cdot k)$**.
- **Bản mới (cửa sổ trượt):** khung đầu mất `99.999` phép cộng, `200.000` bước sau mỗi bước chỉ tốn 1 phép cộng và 1 phép trừ → tổng khoảng $499{,}999$ phép tính; thời gian **$O(n)$**, bộ nhớ phụ **$O(n - k + 1) \le O(n)$** cho list `sums`.
