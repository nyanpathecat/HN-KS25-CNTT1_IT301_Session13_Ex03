# Phân tích lỗi: tra cước chuyến đi

## 1. Chạy tay kịch bản (mã hiện tại)

Năm lệnh `put` theo thứ tự: CX0001 (125000), CX0002 (48000), CX0009 (0), CX0017 (230000), CX0028 (61000).

| Lệnh | Ô 6 | Ô 3 |
|---|---|---|
| put CX0001 125000 | `[[CX0001, 125000]]` | `[]` |
| put CX0002 48000 | `[[CX0001, 125000]]` | `[]` (CX0002 vào ô khác) |
| put CX0009 0 | `[[CX0001, 125000], [CX0009, 0]]` | `[]` |
| put CX0017 230000 | `[[CX0001, 125000], [CX0009, 0]]` | `[[CX0017, 230000]]` |
| put CX0028 61000 | `[[CX0001, 125000], [CX0009, 0]]` | `[[CX0017, 230000], [CX0028, 61000]]` |

Sau năm lệnh `put`:
- Ô 6 = `[[CX0001, 125000], [CX0009, 0]]`
- Ô 3 = `[[CX0017, 230000], [CX0028, 61000]]`

## 2. Chạy tay get("CX0028") với mã hiện tại

`get("CX0028")` lấy ô 3: `[[CX0017, 230000], [CX0028, 61000]]`.
Mã hiện tại chỉ kiểm tra `bucket[0]`, tức cặp đầu tiên `[CX0017, 230000]`.
`bucket[0][0] == "CX0028"` là sai (vì là `"CX0017"`), nên hàm bỏ qua cả ô và trả `None`.
Nó không xem cặp thứ hai `[CX0028, 61000]`, dù cặp này có trong bảng.
Đây là lỗi va chạm: `get` chỉ xem cặp đầu tiên của ô, không duyệt hết ô.

## 3. Chuyến nào tra được trong cùng một ô

Chuyến nằm ở **vị trí đầu tiên** của ô (cặp `bucket[0]`) thì tra được.
`CX0017` được thêm vào ô 3 trước nên đứng đầu ô, nên `get("CX0017")` trả 230000.
`CX0028` được thêm sau nên đứng thứ hai, nên `get("CX0028")` trả `None`.
Cùng lý do, trong ô 6, `CX0001` (đứng đầu) tra được còn `CX0009` (đứng sau) bị báo không tìm thấy.
Vậy thứ tự thêm vào ô quyết định chuyến nào tra được, không phải mã chuyến.

## 4. Dòng làm default bị bỏ qua

Hai dòng gây lỗi:

```python
if bucket and bucket[0][0] == code:
    return bucket[0][1]
return None
```

Dòng `return None` luôn trả `None`, bỏ qua tham số `default`.
Với `get("CX0099", -1)`: `bucket` là list rỗng nên `if` sai, hàm chạy tới `return None` và trả `None` thay vì `-1`.

Sửa theo đặc tả:

```python
def get(self, code, default=None):
    bucket = self._buckets[self._index(code)]
    for pair in bucket:
        if pair[0] == code:
            return pair[1]
    return default
```

Hàm duyệt hết các cặp trong ô. Gặp mã thì trả cước. Hết ô thì trả `default`.

## 5. if fare: và chuyến 0 đồng

Sau khi sửa `get`, kịch bản in `Chuyến CX0009: 0đ`? **Chưa.**
`ledger.get("CX0009")` trả đúng `0`. Nhưng `fare_message` có:

```python
fare = ledger.get(code)
if fare:
```

Trong Python, `if fare:` xét `0` là sai (falsy). Nên với cước 0 đồng, `if fare:` sai và hàm in `"Không tìm thấy chuyến CX0009"`.

Các giá trị khác cũng bị `if fare:` coi là "không có": `0`, `0.0`, `""` (chuỗi rỗng), `None`, list rỗng `[]`, tuple rỗng, dict rỗng, set rỗng, và `False`.
Với cước, nguy hiểm nhất là `0` (chuyến miễn phí). `None` là giá trị đánh dấu "không có".

## 6. Hai cách phân biệt 0 đồng với không có

**Cách A: kiểm tra `fare is None`**

```python
fare = ledger.get(code)   # default là None
if fare is not None:
    return "Chuyến " + code + ": " + money(fare) + "đ"
return "Không tìm thấy chuyến " + code
```

- `0` khác `None` nên `0 is not None` là đúng, in `0đ`.
- Mã không có trả `None`, nên in "Không tìm thấy".
- `None` là giá trị đánh dấu riêng, không thể trùng với cước hợp lệ (cước là số nguyên).

**Cách B: gọi `get(code, -1)` rồi so với `-1`**

```python
fare = ledger.get(code, -1)
if fare != -1:
    ...
```

- `0` khác `-1`, nên 0 đồng vẫn hiện đúng.
- Mã không có trả `-1`, nên báo không tìm thấy.
- Nhưng nếu sau này có cước âm (ví dụ `-1` đồng do hoàn tiền), thì `-1` vừa là cước thật vừa là dấu "không có", hàm sẽ báo nhầm "Không tìm thấy".

**Kết luận:** Cách A (`fare is None`) an toàn hơn. `None` là giá trị đánh dấu nằm ngoài miền cước (số nguyên), nên không đụng với cước 0 hay cước âm. Cách B phụ thuộc vào việc `-1` không bao giờ là cước hợp lệ. Trong mã đã chọn Cách A.

## 7. Chi phí duyệt cả ô

Không chậm đi đáng kể với hàm băm rải đều.
Ô có trung bình `n / m` cặp, với `n` là số khóa, `m` là số ô. Đó là hệ số tải `α = n / m`.

- Khi `α = 0,5`: một ô có trung bình 0,5 cặp.
  - Tra khóa có trong bảng: so sánh trung bình `1 + α/2 = 1,25` cặp (tìm thấy khoảng giữa ô).
  - Tra khóa không có: phải duyệt hết ô, so sánh trung bình `α = 0,5` cặp.
  - Tính chung, một lần `get` so sánh trung bình khoảng **1 cặp** (cỡ 1 đến 1,25 tùy cách tính).
- Chi phí trung bình là `O(1 + α)`, tức `O(1)` khi `α` là hằng số nhỏ.
- Mã cũ chỉ xem 1 cặp nên sai với va chạm. Duyệt cả ô chỉ thêm vài phép so sánh mã (vài chu kỳ CPU), không đáng kể so với hàng trăm nghìn chuyến mỗi ngày.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chuyến đầu ô: `put("CX0002", 48000)`, `get("CX0002")` | `48000` | `48000` (đúng) |
| Chuyến thứ hai cùng ô: `put("CX0017", 230000)`, `put("CX0028", 61000)` (cùng ô 3), `get("CX0028")` | `61000` | `61000` (đúng) |
| Chuyến thứ ba cùng ô: `put("CX0006", 10000)`, `put("CX0017", 230000)`, `put("CX0028", 61000)` (cùng ô 3), `get("CX0028")` | `61000` (cặp thứ ba trong ô) | `61000` (đúng) |
| Chuyến 0 đồng: `get("CX0009")` và `fare_message(ledger, "CX0009")` | `0` và `"Chuyến CX0009: 0đ"` | `0` và `"Chuyến CX0009: 0đ"` (đúng) |
| Mã không có, không có `default`: `get("CX0099")` | `None` | `None` (đúng) |
| Mã không có, có `default`: `get("CX0099", -1)` | `-1` | `-1` (đúng) |
| Bảng rỗng: `TripLedger().get("CX0001", "trống")` | `"trống"` | `"trống"` (đúng) |
| Bảng rỗng, không có `default`: `TripLedger().get("CX0001")` | `None` | `None` (đúng) |
