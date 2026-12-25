
# PHÂN TÍCH BÀI 1: LỖI MÁY QUÉT GHN

## 1. Phân tích lỗi mã nguồn cũ

Hàm find_order cũ có hai lỗi:

- Lỗi thứ nhất: Điều kiện vòng lặp sử dụng `while lo < hi`.
  Khi lo bằng hi, đoạn tìm kiếm vẫn còn một phần tử nhưng vòng lặp đã dừng. Điều này khiến thuật toán bỏ sót phần tử cuối cùng còn lại.

- Lỗi thứ hai: Lệnh `steps += 1` đặt sau điều kiện kiểm tra tìm thấy.
  Nếu tìm thấy mã ngay lần xét đầu tiên, hàm return trước khi tăng steps. Vì vậy nhật ký ghi thiếu số bước.

## 2. Chạy tay mã cũ khi tìm GH10021

Dữ liệu:

```python
codes = [
    "GH10021", "GH10047", "GH10052", "GH10088",
    "GH10113", "GH10160", "GH10194", "GH10230"
]
```

Mã cần tìm: GH10021.

| Vòng | lo | hi | mid | codes[mid] | steps | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | GH10088 | 1 | GH10088 > GH10021, cập nhật hi = 2 |
| 2 | 0 | 2 | 1 | GH10047 | 2 | GH10047 > GH10021, cập nhật hi = 0 |

Sau vòng 2:
- lo = 0.
- hi = 0.
- Điều kiện `lo < hi` trở thành sai.
- Vòng lặp dừng khi phần tử tại vị trí 0 vẫn chưa được xét.

Kết quả sai: `(None, 2)`.

Nguyên nhân là điều kiện vòng lặp không cho phép xét phần tử cuối cùng khi lo bằng hi.

## 3. Giải thích hai lỗi

### Lỗi điều kiện vòng lặp

Code cũ:

```python
while lo < hi:
```

Code đúng:

```python
while lo <= hi:
```

Khi lo bằng hi, đoạn tìm kiếm vẫn còn một phần tử cần xét.

Lỗi này trái với bước B2 của giải thuật tìm kiếm nhị phân.

### Lỗi đếm số bước

Code cũ đặt:

```python
if codes[mid] == code:
    return mid, steps

steps += 1
```

Khi tìm thấy mã, lệnh return chạy trước lệnh tăng steps.

Cách sửa là đặt `steps += 1` ngay sau khi tính mid và trước khi kiểm tra mã.

Lỗi này trái với bước B3 của giải thuật.

### Vì sao GH10088 không bị lỗi vị trí?

GH10088 nằm ngay tại vị trí mid = 3 trong lần xét đầu tiên. Vì vậy thuật toán tìm thấy ngay và trả đúng vị trí.

Tuy nhiên, do lệnh đếm nằm sau return nên số bước bị ghi là 0 thay vì 1.

## 4. Chạy tay GH10230 sau khi sửa

Mã cần tìm: GH10230.

| Vòng | lo | hi | mid | codes[mid] | steps | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | GH10088 | 1 | Nhỏ hơn, cập nhật lo = 4 |
| 2 | 4 | 7 | 5 | GH10160 | 2 | Nhỏ hơn, cập nhật lo = 6 |
| 3 | 6 | 7 | 6 | GH10194 | 3 | Nhỏ hơn, cập nhật lo = 7 |
| 4 | 7 | 7 | 7 | GH10230 | 4 | Tìm thấy, trả về vị trí 7 |

Kết quả:

```python
(7, 4)
```

## 5. Số bước tối đa với 1.000 mã

Số bước tối đa là 10.

Giải thích:

Mỗi lần tìm kiếm nhị phân, phạm vi tìm kiếm giảm khoảng một nửa.

Ta có:

- 2^9 = 512 < 1000.
- 2^10 = 1024 >= 1000.

Do đó, cần tối đa 10 lần xét để tìm kiếm trong 1.000 phần tử.

Mã nằm đúng tại vị trí mid của lần xét đầu tiên chỉ cần 1 bước.

## 6. Trường hợp list rỗng

Khi:

```python
codes = []
```

Ta có:

```python
lo = 0
hi = -1
```

Điều kiện:

```python
lo <= hi
```

tương đương:

```python
0 <= -1
```

Điều kiện sai ngay từ đầu nên vòng lặp không chạy.

Hàm trả về:

```python
(None, 0)
```

Hàm không truy cập bất kỳ phần tử nào của codes vì không có phần tử để xét.

## 7. Độ phức tạp

- Độ phức tạp thời gian: O(log n), vì mỗi lần lặp loại bỏ khoảng một nửa phạm vi tìm kiếm.
- Độ phức tạp bộ nhớ phụ: O(1), vì thuật toán chỉ sử dụng các biến lo, hi, mid và steps, không tạo thêm list.

## 8. Bộ dữ liệu kiểm thử

| STT | Trường hợp | List | Mã cần tìm | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | List rỗng | [] | GH10021 | (None, 0) |
| 2 | Một mã, tìm thấy | ["GH10021"] | GH10021 | (0, 1) |
| 3 | Một mã, không tìm thấy | ["GH10021"] | GH10022 | (None, 1) |
| 4 | Mã đầu | List 8 mã của đề | GH10021 | (0, 3) |
| 5 | Mã cuối | List 8 mã của đề | GH10230 | (7, 4) |
| 6 | Mã không có | List 8 mã của đề | GH10100 | (None, 3) |

### Kết quả chạy kiểm thử

Sau khi sửa hàm, kết quả mong đợi khi chạy:

```bash
python tra_van_don.py
```

```text
GH10088: vị trí 3, 1 bước
GH10021: vị trí 0, 3 bước
GH10230: vị trí 7, 4 bước
GH10100: không có, 3 bước
GH10021: không có, 0 bước
```

Kết quả khi chạy:

```bash
pytest -q
```

Cả 5 bài kiểm thử đều đạt.
