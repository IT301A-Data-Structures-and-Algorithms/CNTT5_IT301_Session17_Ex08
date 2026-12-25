# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến

## 1. Chạy tay mã hiện tại

| Bảng | k | Cặp được so | Kết quả |
|---|---|---|---|
| Máy chủ A (4 chuyến, `k` dự kiến 0 đến 3) | 0 | FT101 (250) và FT103 (250) | `250 >= 250` → Đúng, trả ngay `Sai ở vị trí 1: FT101 đứng trước FT103` (báo sai nhầm) |
| Máy chủ A | 1, 2, 3 | không chạy tới | hàm đã `return` ở `k = 0` |
| Tuyến một chuyến (`k` dự kiến 0) | 0 | FT102 và `ranking[1]` (không tồn tại) | `IndexError: list index out of range` |

## 2. Lỗi báo sai bảng đúng

Dòng sai là `if a[1] >= b[1]:`. Dấu `>=` coi hai chuyến **cùng giá** là vi phạm.

Quy tắc bị hiểu sai là "giá tăng dần; cùng giá thì giờ sớm trước": cùng giá là hợp lệ, chỉ cần xét tiếp giờ. FT101 (05:30) và FT103 (09:15) cùng giá 250, giờ sớm đứng trước, nên bảng A đúng.

## 3. Lỗi IndexError

- Dòng phát sinh lỗi: `a, b = ranking[k], ranking[k + 1]`.
- Nguyên nhân gốc: `for k in range(len(ranking)):` chạy dư một lượt. Với `k = n - 1` (chuyến cuối), `ranking[k + 1]` là `ranking[n]`, nằm ngoài list. n chuyến chỉ có n − 1 cặp kề nhau nên phải dùng `range(len(ranking) - 1)`.

Máy chủ B và C không báo lỗi Python vì hàm gặp cặp bị coi là sai và `return` trước khi tới lượt dư: B dừng ở `k = 0`, C dừng ở `k = 1`, trong khi lượt dư là `k = 2`. Lỗi vẫn nằm đó, chỉ là chưa chạy tới.

Sau khi sửa, bảng một chuyến cho `range(0)`, bảng rỗng cho `range(-1)`; cả hai đều không lặp lượt nào nên trả `Đúng thứ tự`.

## 4. Điều kiện còn thiếu

Đổi `>=` thành `>` thì máy chủ B **không còn bị phát hiện**. Cặp FT103 (09:15, 250) và FT101 (05:30, 250) có `250 > 250` là Sai nên được cho qua, dù giờ đang ngược; cặp sau `250 > 275` cũng Sai.

- Nếu đã sửa vòng lặp thành `n - 1`: hàm trả `Đúng thứ tự` cho máy chủ B, tức bỏ lọt bảng sai.
- Nếu chưa sửa vòng lặp: không còn cặp nào làm hàm dừng sớm nên máy chủ B, và cả A, chạy tới lượt dư và gặp `IndexError`.

Điều kiện còn thiếu: **khi giá bằng nhau, giờ của chuyến trước lớn hơn giờ của chuyến sau cũng là vi phạm** (`a[1] == b[1] and a[0] > b[0]`).

## 5. Điều kiện đúng hai cách

Cách 1, so sánh tuple (dùng trong bài nộp):

```python
if (a[1], a[0]) > (b[1], b[0]):
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

Phải ghép lại thành `(giá, giờ)` vì tuple gốc để giờ ở trước. Không đưa mã chuyến vào, và dùng `>` chứ không phải `>=`, để hai chuyến trùng cả giá lẫn giờ vẫn hợp lệ.

Cách 2, `if` lồng nhau:

```python
sai = False
if a[1] > b[1]:
    sai = True
elif a[1] == b[1]:
    if a[0] > b[0]:
        sai = True
if sai:
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

Chạy tay trên máy chủ B, `k = 0`, `a` = FT103 (09:15, 250), `b` = FT101 (05:30, 250):

| Cách | Các bước | Kết quả |
|---|---|---|
| Tuple | `(250, "09:15") > (250, "05:30")`: giá bằng nhau, so tiếp `"09:15" > "05:30"` → Đúng | `Sai ở vị trí 1: FT103 đứng trước FT101` |
| `if` lồng nhau | `250 > 250` → Sai; `250 == 250` → Đúng; `"09:15" > "05:30"` → Đúng, `sai = True` | `Sai ở vị trí 1: FT103 đứng trước FT101` |

Hai cách cho cùng kết quả và cùng dừng ở `k = 0`.

## 6. Lỗi và loại bảng bị ảnh hưởng

| Loại bảng | Lỗi `>=` | Lỗi vòng lặp dư một lượt |
|---|---|---|
| Bảng đúng | Có: báo sai nhầm nếu có hai chuyến kề nhau cùng giá | Có: `IndexError` nếu mọi giá đều khác nhau, vì không có cặp nào làm hàm dừng sớm |
| Bảng sai giờ | Vẫn bị báo sai, nhưng vì giá bằng nhau chứ không phải vì giờ; vị trí có thể sai nếu phía trước có cặp cùng giá hợp lệ | Không lộ ra, vì hàm `return` trước |
| Bảng sai giá | Vẫn bị báo sai; vị trí có thể sai nếu phía trước có cặp cùng giá hợp lệ | Không lộ ra, vì hàm `return` trước |
| Bảng rỗng | Không | Không: `range(0)` không lặp |
| Bảng một chuyến | Không: chưa kịp so giá | Có: `IndexError` ngay ở `k = 0` |

Ví dụ báo sai vị trí: bộ thử 3 ở mục 8 sai ở vị trí 3, nhưng mã cũ báo vị trí 1.

## 7. Độ phức tạp, so với xếp lại

Bảng n chuyến (n ≥ 1) cần nhiều nhất **n − 1** phép so sánh cặp, xảy ra khi bảng đúng hoặc cặp sai nằm ở cuối. Tốt nhất là 1 phép, khi cặp đầu đã sai. Thời gian xấu nhất **O(n)**.

| | Xét từng cặp kề nhau | `sorted` rồi so hai list |
|---|---|---|
| Thời gian | O(n), dừng ngay ở cặp sai đầu tiên | O(n log n) ở trường hợp xấu nhất; O(n) nếu bảng đã đúng thứ tự (Timsort) |
| Bộ nhớ phụ | O(1) | O(n) cho list mới |
| Chỉ ra cặp sai | Có sẵn vị trí `k` | Không: chỗ khác nhau đầu tiên của hai list chưa chắc là cặp kề vi phạm, vẫn phải duyệt thêm |

Xét từng cặp là đủ vì quan hệ "không lớn hơn" theo `(giá, giờ)` có tính bắc cầu: mọi cặp kề nhau đúng thì cả bảng đúng.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng rỗng: `[]` | `Đúng thứ tự` | `Đúng thứ tự` (mã cũ: `Đúng thứ tự`) |
| Trùng cả giá lẫn giờ: `[("07:00",310,"FT102"), ("07:00",310,"FT112")]` | `Đúng thứ tự` | `Đúng thứ tự` (mã cũ: `Sai ở vị trí 1: FT102 đứng trước FT112`) |
| Cặp sai ở cuối bảng: `[("05:30",250,"FT101"), ("09:15",250,"FT103"), ("06:30",290,"FT108"), ("10:00",275,"FT110")]` | `Sai ở vị trí 3: FT108 đứng trước FT110` | `Sai ở vị trí 3: FT108 đứng trước FT110` (mã cũ: `Sai ở vị trí 1: FT101 đứng trước FT103`) |
| Cặp sai ở đầu bảng: `[("06:30",290,"FT108"), ("05:30",250,"FT101"), ("09:15",250,"FT103"), ("10:00",275,"FT110")]` | `Sai ở vị trí 1: FT108 đứng trước FT101` | `Sai ở vị trí 1: FT108 đứng trước FT101` (mã cũ: cũng vậy) |

Chạy `python kiem_tra_xep_hang.py` sau khi sửa:

```
Máy chủ A: Đúng thứ tự
Máy chủ B: Sai ở vị trí 1: FT103 đứng trước FT101
Máy chủ C: Sai ở vị trí 2: FT108 đứng trước FT110
Tuyến một chuyến: Đúng thứ tự
```

Chạy `pytest -q`: `5 passed` (mã cũ: `3 failed, 2 passed`).
