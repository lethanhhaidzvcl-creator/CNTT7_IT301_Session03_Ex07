# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay `balance_after(10000000, 6, 3)` của mã hiện tại

Mã cũ gọi đệ quy về `years = 1`, sau đó cộng thêm tiền lãi cố định tính từ `principal` ở mỗi tầng:

| Tầng (`years`) | Giá trị trả về | Phép tính |
|---|---:|---|
| 1 | 10.600.000 | 10.000.000 + 10.000.000 × 6 // 100 |
| 2 | 11.200.000 | 10.600.000 + 10.000.000 × 6 // 100 |
| 3 | 11.800.000 | 11.200.000 + 10.000.000 × 6 // 100 |

Lãi ở mọi tầng đều được tính trên `principal` (10.000.000đ), không phải số dư đầu năm tương ứng. Vì vậy mã cũ đang tính lãi đơn. Năm 1 vẫn đúng vì số dư đầu năm thứ nhất chính là tiền gửi ban đầu.

## 2. Phần ghép đúng của `balance_after`

Đặt `previous_balance` là số dư sau `years - 1` năm. Lãi năm hiện tại phải tính trên số dư này:

```python
previous_balance = balance_after(principal, rate, years - 1)
interest = previous_balance * rate // 100
return previous_balance + interest
```

Với 10.000.000đ và 6%/năm:
- Năm 0: 10.000.000đ
- Năm 1: 10.000.000 + 600.000 = 10.600.000đ
- Năm 2: 10.600.000 + 636.000 = 11.236.000đ
- Năm 3: 11.236.000 + 674.160 = 11.910.160đ

## 3. `years = 0` và trường hợp cơ sở đúng

Trong mã hiện tại, điều kiện `years == 1` bỏ sót `years = 0`. Lời gọi tiếp theo là `balance_after(10000000, 6, -1)`, rồi `-2`, `-3`, ... nên không tiến tới trường hợp cơ sở và gây `RecursionError`.

Trường hợp cơ sở đúng là `if years == 0: return principal`, vì 0 năm là đầu vào hợp lệ nhỏ nhất và số dư khi chưa qua năm nào chính là tiền gửi ban đầu.

## 4. Chạy tay `history(10000000, 6, 2)` của mã hiện tại

- Tầng `years = 0` trả về `[10000000]`.
- Tầng `years = 1` gọi `.append(10600000)` trên list đó. `append` sửa list tại chỗ nhưng trả về `None`, nên tầng `years = 1` trả về `None`.
- Tầng `years = 2` nhận `None` từ tầng trước rồi gọi `None.append(...)`, gây `AttributeError: 'NoneType' object has no attribute 'append'`.

Vậy tầng `years = 1` trả về `None`; tầng `years = 2` gây `AttributeError`.

## 5. Sửa `history`; số lời gọi

Bản sửa lấy lịch sử của `years - 1`, đọc số dư cuối bằng `balances[-1]`, tính lãi trên số dư đó, thêm số dư mới rồi `return balances`. Không viết `return balances.append(...)` vì `append` trả về `None`.

Bản sửa không gọi `balance_after` ở mỗi tầng. Với `years = n`, `history` có n lần gọi đệ quy và một lần chạy ở trường hợp cơ sở (tổng cộng n + 1 lần vào hàm). Mỗi năm chỉ tính lãi một lần. Nếu gọi `balance_after(..., years)` ở mỗi tầng của history, tổng số lần gọi hàm `balance_after` cộng dồn là 1 + 2 + ... + n = n(n + 1) / 2. Dùng số dư cuối của lịch sử trước giúp tránh việc tính lại này.

## 6. Làm tròn xuống từng năm và làm tròn ở cuối

Ngân hàng quy định lấy phần nguyên của tiền lãi ở từng năm rồi cộng vào số dư. Phần lẻ bị bỏ đi trong năm đó không được mang sang năm sau. Nếu giữ phần lẻ qua nhiều năm rồi mới làm tròn một lần ở cuối, kết quả có thể khác.

Ví dụ: gửi 999đ, lãi 7%/năm, trong 2 năm.
- Làm tròn xuống từng năm: năm 1 được 999 + (999 × 7 // 100) = 1.068đ; năm 2 được 1.068 + (1.068 × 7 // 100) = **1.142đ**.
- Giữ phần lẻ rồi làm tròn xuống ở cuối: 999 × 1,07 × 1,07 = 1.143,8559; làm tròn xuống cuối kỳ = **1.143đ**.

Hai kết quả khác nhau (1.142đ và 1.143đ), nên phải làm tròn xuống ngay trong từng năm.
