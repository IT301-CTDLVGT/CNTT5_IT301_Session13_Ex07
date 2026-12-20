# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Khởi tạo: `districts = ["Ba Đình", "Cầu Giấy", "Hai Bà Trưng"]`.
`groups = dict.fromkeys(districts, [])` tạo ra `{'Ba Đình': [], 'Cầu Giấy': [], 'Hai Bà Trưng': []}` (cả 3 khóa trỏ tới **cùng một** đối tượng `list`).

| Chuyến | `groups` sau chuyến | Số đối tượng `list` khác nhau trong `groups` |
|---|---|---|
| Khởi tạo | `{'Ba Đình': [], 'Cầu Giấy': [], 'Hai Bà Trưng': []}` | 1 |
| `('CX101', 'Ba Đình')` | `{'Ba Đình': ['CX101'], 'Cầu Giấy': ['CX101'], 'Hai Bà Trưng': ['CX101']}` | 1 |
| `('CX102', 'Cầu Giấy')` | `{'Ba Đình': ['CX101', 'CX102'], 'Cầu Giấy': ['CX101', 'CX102'], 'Hai Bà Trưng': ['CX101', 'CX102']}` | 1 |
| `('CX103', 'Ba Đình')` | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103']}` | 1 |
| `('CX104', 'Long Biên')` | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103'], 'Khác': ['CX104']}` | 2 |
| `('CX105', 'Cầu Giấy')` | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105'], 'Khác': ['CX104']}` | 2 |
| `('CX106', 'Ba Đình')` | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX104']}` | 2 |
| `('CX107', 'Gia Lâm')` | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX107']}` | 2 |

**Kiểm chứng số đối tượng `list` bằng `id(...)`:**

Sau khi chạy hết 7 chuyến, trong `groups` chỉ có **2** đối tượng `list` khác nhau (dù có 4 khóa):
- 3 khóa `'Ba Đình'`, `'Cầu Giấy'`, `'Hai Bà Trưng'` có **cùng một `id`** (trỏ về cùng một list duy nhất).
- Khóa `'Khác'` có **một `id` khác** (list mới tạo khi gán `groups["Khác"] = ["CX107"]`, thay thế list cũ `["CX104"]`).

Kết quả kiểm chứng thực tế bằng Python (`{k: id(v) for k, v in groups.items()}`):
```text
{'Ba Đình': 1759060460416, 'Cầu Giấy': 1759060460416, 'Hai Bà Trưng': 1759060460416, 'Khác': 1759055404864}
len({id(v) for v in groups.values()}) == 2
```
*(Giá trị số nguyên của `id` thay đổi theo từng lần chạy, nhưng 3 khóa đầu luôn trùng `id` và khác `id` của `'Khác'`.)*

## 2. Vì sao các quận dùng chung list

Trong Python, khi gọi `dict.fromkeys(districts, [])`, biểu thức đối số `[]` được **tính giá trị đúng một lần duy nhất** trước khi hàm `fromkeys` thực thi, tạo ra **một đối tượng `list` duy nhất** trong bộ nhớ. Sau đó, `fromkeys` gán **cùng một tham chiếu** tới đối tượng `list` đó cho mọi khóa trong `districts`.

Vì `list` là kiểu khả biến (mutable), khi gọi `groups[district].append(code)` cho một quận, ta đang sửa trực tiếp đối tượng `list` dùng chung đó, nên toàn bộ các quận còn lại trong `districts` (kể cả `Hai Bà Trưng` không có khách) đều thấy danh sách chuyến bị thêm vào.

**Viết lại phần khởi tạo để mỗi quận có list riêng:**

```python
groups = {district: [] for district in districts}
```

Với dict comprehension, biểu thức `[]` được tạo mới ở **mỗi vòng lặp**, nên mỗi quận sở hữu một đối tượng `list` độc lập (các `id` đều khác nhau).

## 3. Lỗi của khóa "Khác"

- **Dòng gây lỗi:** Dòng 13 trong mã cũ:
  ```python
  groups["Khác"] = [code]
  ```
  Mỗi khi gặp chuyến ở quận ngoài danh sách `districts`, dòng này **ghi đè** `groups["Khác"]` bằng một list mới chỉ gồm đúng chuyến hiện tại `[code]`, làm mất toàn bộ các chuyến ngoài danh sách trước đó (khi gặp `CX107` ở `Gia Lâm`, `CX104` ở `Long Biên` bị ghi đè mất).

- **Cách sửa 1 (dùng `setdefault`):**
  ```python
  groups.setdefault("Khác", []).append(code)
  ```
- **Cách sửa 2 (dùng `if` kiểm tra khóa):**
  ```python
  if "Khác" not in groups:
      groups["Khác"] = []
  groups["Khác"].append(code)
  ```

- **So sánh độ phức tạp:** Hai cách **có cùng độ phức tạp thời gian là O(1) trung bình** cho mỗi chuyến (tra cứu khóa trong bảng băm `dict` tốn O(1) trung bình và `list.append` tốn O(1) khấu hao). Về chi tiết thực thi, `setdefault("Khác", [])` luôn tạo một list rỗng tạm `[]` làm tham số mỗi lần gọi dù khóa đã tồn tại, còn cách dùng `if` chỉ cấp phát list rỗng đúng một lần khi gặp chuyến `"Khác"` đầu tiên; tuy nhiên cả hai đều đạt O(1) trung bình.

## 4. `max(groups, key=len)` so sánh gì

- Khi truyền trực tiếp `dict` `groups` vào `max(groups, key=len)`, Python duyệt qua **các khóa (tên quận, kiểu `str`)** của `groups` và gọi `key(khóa) = len(khóa)` — tức là so sánh **độ dài chuỗi tên quận** (số ký tự), hoàn toàn **không** so sánh số lượng chuyến `len(groups[khóa])`.
- Trong kịch bản hiện tại, độ dài tên các quận là:
  - `len("Ba Đình") = 7`
  - `len("Cầu Giấy") = 8`
  - `len("Hai Bà Trưng") = 12`
  - `len("Khác") = 4`

  Do `"Hai Bà Trưng"` có độ dài chuỗi lớn nhất (12 ký tự), `max(groups, key=len)` trả về `"Hai Bà Trưng"` dù quận này không có chuyến nào (và trong mã lỗi thậm chí cả 3 quận đều có cùng số phần tử).

- **Viết lại `busiest` bằng một vòng lặp** (đúng quy tắc bằng nhau thì lấy quận đứng trước):
  ```python
  def busiest(groups):
      if not groups:
          return None
      best_district = None
      best_count = -1
      for district, trip_list in groups.items():
          if len(trip_list) > best_count:
              best_count = len(trip_list)
              best_district = district
      return best_district
  ```

## 5. Quy tắc khi bằng nhau

- Nếu đổi điều kiện so sánh trong `busiest` từ `>` sang `>=`, thì mỗi khi gặp quận phía sau có số chuyến bằng `best_count`, `best_district` sẽ bị cập nhật đè. Kết quả là khi nhiều quận có cùng số chuyến nhiều nhất, hệ thống sẽ chọn **quận đứng cuối cùng** (thay vì quận đứng đầu tiên như đặc tả).
- **Vì sao đặc tả cần quy tắc rõ ràng cho trường hợp bằng nhau:**
  - Đảm bảo tính **xác định (deterministic)** và nhất quán: cùng một dữ liệu đầu vào phải luôn cho ra đúng một quận duy nhất, không phụ thuộc cách cài đặt chủ quan của từng lập trình viên.
  - Phục vụ nghiệp vụ điều phối (ưu tiên theo thứ tự các quận trưởng ca theo dõi trên bảng) và giúp viết kiểm thử tự động chính xác mà không bị mập mờ kết quả mong đợi.

## 6. Độ phức tạp

Gọi $n$ là số chuyến (`len(trips)`) và $k$ là số quận theo dõi (`len(districts)`):

- **`group_by_district(trips, districts)` sau khi sửa:**
  - Khởi tạo `{district: [] for district in districts}`: tốn **O(k)** thời gian và **O(k)** bộ nhớ.
  - Vòng lặp duyệt qua $n$ chuyến: mỗi bước kiểm tra `district in groups` tốn **O(1)** trung bình, thao tác `append` / `setdefault` tốn **O(1)** khấu hao trung bình $\Rightarrow$ tổng vòng lặp tốn **O(n)** trung bình.
  - **Tổng thời gian:** **O(n + k)** trung bình. **Bộ nhớ phụ:** **O(n + k)** để lưu $k$ (hoặc $k+1$) khóa và tổng cộng $n$ mã chuyến trong các list.
- **Kiểm tra `district in groups` tốn bao nhiêu và vì sao không kiểm tra `district in districts`?**
  - `groups` là `dict` (cài đặt bằng bảng băm), nên `district in groups` tốn **O(1) trung bình**.
  - `districts` là `list`, nên `district in districts` phải duyệt tuyến tính từng phần tử, tốn **O(k)** cho mỗi chuyến. Nếu dùng `district in districts`, toàn bộ vòng lặp $n$ chuyến sẽ tốn **O(n * k)** thời gian, chậm đi rất nhiều khi $n$ và $k$ lớn (ví dụ 60.000 chuyến với nhiều quận).
- **`busiest(groups)`:** duyệt qua tối đa $k + 1$ khóa trong `groups`, mỗi bước lấy `len(trip_list)` trong O(1), nên tốn **O(k)** thời gian và **O(1)** bộ nhớ phụ.

## 7. Thứ tự khóa

- **Thứ tự khóa của `dict` trả về sau khi sửa:** Từ Python 3.7 trở lên, `dict` luôn bảo toàn **thứ tự chèn khóa (insertion order)**. Các khóa trong `groups` sẽ theo đúng thứ tự xuất hiện của `districts`, và nếu có ít nhất một chuyến ngoài danh sách thì khóa `"Khác"` đứng ở vị trí cuối cùng.
- **Vì sao `"Khác"` luôn đứng cuối mà không cần sắp xếp?**
  - Ở bước khởi tạo `{district: [] for district in districts}`, toàn bộ các quận được theo dõi đều đã được chèn sẵn vào `groups` theo đúng thứ tự của `districts`, còn `"Khác"` chưa hề tồn tại.
  - Chỉ đến vòng lặp duyệt `trips`, khi gặp chuyến ngoài danh sách đầu tiên, `groups.setdefault("Khác", [])` mới chèn khóa `"Khác"` vào cuối bảng `dict`. Các chuyến ngoài danh sách tiếp theo chỉ `append` vào list sẵn có mà không thay đổi vị trí khóa. Nếu không có chuyến nào ngoài danh sách, khóa `"Khác"` không được tạo ra. Vì vậy `"Khác"` luôn tự nhiên nằm sau cùng mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| STT | Kịch bản | Dữ liệu (`trips`, `districts`) | Kết quả mong đợi (`groups` / `busiest`) | Sau khi sửa (chạy thực tế) |
|---|---|---|---|---|
| 1 | Không có chuyến | `trips = []`, `districts = ["Ba Đình", "Cầu Giấy"]` | `{'Ba Đình': [], 'Cầu Giấy': []}` / `'Ba Đình'` | `{'Ba Đình': [], 'Cầu Giấy': []}` / `'Ba Đình'` (Khớp) |
| 2 | Mọi chuyến đều ở quận ngoài danh sách | `trips = [("CX1", "Long Biên"), ("CX2", "Gia Lâm")]`, `districts = ["Ba Đình", "Cầu Giấy"]` | `{'Ba Đình': [], 'Cầu Giấy': [], 'Khác': ['CX1', 'CX2']}` / `'Khác'` | `{'Ba Đình': [], 'Cầu Giấy': [], 'Khác': ['CX1', 'CX2']}` / `'Khác'` (Khớp) |
| 3 | Danh sách quận rỗng | `trips = [("CX1", "Ba Đình"), ("CX2", "Long Biên")]`, `districts = []` | `{'Khác': ['CX1', 'CX2']}` / `'Khác'` *(nếu `trips` cũng rỗng thì `{}` / `None`)* | `{'Khác': ['CX1', 'CX2']}` / `'Khác'` (Khớp) |
| 4 | Hai quận bằng số chuyến | `trips = [("CX1", "Tây Hồ"), ("CX2", "Hoàn Kiếm")]`, `districts = ["Tây Hồ", "Hoàn Kiếm", "Bắc Từ Liêm"]` | `{'Tây Hồ': ['CX1'], 'Hoàn Kiếm': ['CX2'], 'Bắc Từ Liêm': []}` / `'Tây Hồ'` | `{'Tây Hồ': ['CX1'], 'Hoàn Kiếm': ['CX2'], 'Bắc Từ Liêm': []}` / `'Tây Hồ'` (Khớp) |
| 5 | Quận có tên dài nhất nhưng ít chuyến nhất | `trips = [("CX1", "Ba Đình"), ("CX2", "Ba Đình")]`, `districts = ["Ba Đình", "Bắc Từ Liêm"]` | `{'Ba Đình': ['CX1', 'CX2'], 'Bắc Từ Liêm': []}` / `'Ba Đình'` | `{'Ba Đình': ['CX1', 'CX2'], 'Bắc Từ Liêm': []}` / `'Ba Đình'` (Khớp) |
