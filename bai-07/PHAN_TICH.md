# Phân tích lỗi: hàm đo hiệu năng

## 1. Tính tay thời gian thật ở n = 1.000
- Thời gian thật của một lần `scan_catalog` không bị máy làm chậm là `0.002 * 1000 / 1000 = 0.002` giây (`2.000 ms`).
- Thời gian `load_catalog(1000)` là `0.05 * 1000 / 1000 = 0.05` giây (`50.000 ms`).
- Mã hiện tại bấm giờ cả `data = make_input(n)` lẫn `func(data)` vì cả hai đều nằm giữa `start = clock()` và `elapsed = clock() - start`.

## 2. Lỗi bấm giờ cả phần tạo dữ liệu
- Dòng `data = make_input(n)` nằm bên trong vòng lặp `for _ in range(repeat):` sau `start = clock()`.
- Lỗi này trái với bước B1 của đặc tả (mỗi kích thước `n` phải gọi `make_input(n)` một lần, ngoài phần bấm giờ).
- Ngoài việc làm sai số đo, nó còn làm `make_input` bị gọi thừa `repeat - 1` lần cho mỗi kích thước (với `repeat = 5`, gọi thừa **4 lần**).

## 3. Lỗi giữ sai lần chạy
- Mã hiện tại khởi tạo `best = 0` và kiểm tra `if elapsed > best: best = elapsed`, tức giữ **lần chạy chậm nhất (lớn nhất)**.
- Lần chậm nhất không đại diện cho chi phí hàm vì chứa thêm phần nhiễu/máy bận việc khác.
- Cách sửa: khởi tạo `best = None` (hoặc `float("inf")`) và đổi điều kiện thành `if best is None or elapsed < best: best = elapsed`.

## 4. Lỗi đơn vị
- Ở `n = 1.000`, lần chạy đầu tiên (`RUNS[0] = 0`, `NOISE[0] = 0.004`) cộng `0.05` (`load_catalog`) + `0.002` (`scan_catalog`) + `0.004` (`NOISE`) = `0.056` giây.
- `measure` trả về giây trong khi `table` chỉ định dạng `{ms:.3f} ms`, nên thiếu phép đổi từ **giây sang mili giây** (`best * 1000`).

## 5. Bảng số đo sau khi sửa

| n | Thời gian từng lần chạy (ms) | Lần được giữ | Tỉ lệ |
|---|---|---|---|
| 1.000 | 6.000, 2.000, 3.000, 2.500, 4.000 | 2.000 ms (lần 2, NOISE = 0.0) | - |
| 2.000 | 8.000, 4.000, 5.000, 4.500, 6.000 | 4.000 ms (lần 2, NOISE = 0.0) | x2.0 |
| 4.000 | 12.000, 8.000, 9.000, 8.500, 10.000 | 8.000 ms (lần 2, NOISE = 0.0) | x2.0 |
| 8.000 | 20.000, 16.000, 17.000, 16.500, 18.000 | 16.000 ms (lần 2, NOISE = 0.0) | x2.0 |

## 6. Vì sao truyền đồng hồ vào hàm
- Tham số `clock` (mặc định `time.perf_counter`) tách phần đo thời gian khỏi đồng hồ hệ thống.
- Lợi ích cho test: có thể truyền đồng hồ giả lập như `SimClock` để kiểm thử lặp lại chính xác, không phụ thuộc tải máy và giảm test chập chờn.

## 7. Bộ dữ liệu thử

| Tình huống | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `repeat = 1` (`cost = 0.25`, `noise = [0.0]`) | `[(1, 250.0)]` | `[(1, 250.0)]` |
| `sizes` rỗng (`[]`) | `[]` | `[]` |
| Lần chậm nhất nằm đầu (`noise = [0.5, 0.2, 0.0, 0.3]`, `cost = 0.01`) | `[(1, 10.0)]` | `[(1, 10.0)]` |
| Lần chậm nhất nằm cuối (`noise = [0.0, 0.2, 0.9]`, `cost = 0.01`) | `[(1, 10.0)]` | `[(1, 10.0)]` |
| `make_input` rất chậm (`3.0s`, `cost = 0.001`, `repeat = 4`) | Không cộng `3.0s`; `made` gọi 1 lần/kích thước | Khớp (không cộng `3.0s`, gọi đúng 1 lần/kích thước) |