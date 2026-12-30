# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms(rooms)` | `rooms: list[tuple[str, int]]` — danh sách `(mã phòng, giá)` theo thứ tự tầng (chưa xếp). | `list[tuple[str, int]]` mới đã xếp tăng dần theo `(giá, mã phòng)`. | - Bẫy 2: trả list mới, **không đổi** `rooms` gốc.<br>- Bẫy 3: hai phòng cùng giá → mã nhỏ đứng trước.<br>- Bẫy 4: `rooms` rỗng/1 phòng → trả bản sao rỗng/1 phần tử. |
| `find_pair(sorted_rooms, budget)` | `sorted_rooms: list[tuple[str, int]]` (đã xếp tăng dần theo giá), `budget: int`. | `tuple[tuple[int, int], int]` dạng `((lo, hi), steps)` với `0 <= lo < hi < len(sorted_rooms)` và tổng giá bằng `budget`. | - Bẫy 1: nếu truyền list chưa xếp có thể bỏ sót cặp (trả `(None, steps)` sai).<br>- Bẫy 3: 1 phòng → `(None, 0)` (không ghép với chính nó); 2 phòng cùng giá khớp ngân sách → `((0, 1), 1)`.<br>- Bẫy 4: rỗng → `(None, 0)`; không có cặp → `(None, steps)` với `steps <= n - 1`. |
| `pair_rooms(rooms, budget)` | `rooms: list[tuple[str, int]]`, `budget: int`. | `str` dạng `"Ngân sách <budget>: <mã_rẻ> (<giá_rẻ>) + <mã_đắt> (<giá_đắt>), <steps> bước"`. | - Bẫy 1 & 2: tự gọi `sort_rooms(rooms)` nên luôn đúng trên list chưa xếp và giữ nguyên `rooms`.<br>- Bẫy 3: 1 phòng → `"không ghép được, 0 bước"`; 2 phòng cùng giá → in mã nhỏ trước.<br>- Bẫy 4: rỗng → `"không ghép được, 0 bước"`; không khớp → `"không ghép được, <steps> bước"`. |
| `pair_many(rooms, budgets)` | `rooms: list[tuple[str, int]]`, `budgets: list[int]`. | `list[str]` — danh sách dòng kết quả theo đúng thứ tự `budgets`. | - Bẫy 1 & 2: xếp bản sao một lần, giữ nguyên `rooms`.<br>- Bẫy 3 & 4: xử lý từng ngân sách giống `pair_rooms`; `budgets` rỗng → `[]`.<br>- Bẫy 5: 20.000 phòng, 100 ngân sách → gọi `sort_rooms` đúng 1 lần, hoàn tất < 2 giây. |

## 2. Giải thuật find_pair và lưu đồ

### Các bước giải thuật `find_pair(sorted_rooms, budget)`
- **B1:** Khởi tạo hai con trỏ ở hai đầu danh sách đã xếp: `lo = 0`, `hi = len(sorted_rooms) - 1`, và biến đếm `steps = 0`.
- **B2:** Lặp trong khi `lo < hi`:
  - **B2.1:** Tăng `steps += 1` và tính `total = sorted_rooms[lo][1] + sorted_rooms[hi][1]`.
  - **B2.2:** Nếu `total == budget` thì trả về `((lo, hi), steps)` và kết thúc.
  - **B2.3:** Nếu `total > budget` thì giảm `hi -= 1` (loại phòng đắt nhất còn lại).
  - **B2.4:** Ngược lại (`total < budget`) thì tăng `lo += 1` (loại phòng rẻ nhất còn lại).
- **B3:** Khi `lo >= hi` (hết cặp hợp lệ, kể cả trường hợp rỗng hoặc 1 phòng), trả về `(None, steps)`.

### Lưu đồ

```mermaid
flowchart TD
    A["Bắt đầu: lo = 0, hi = n - 1, steps = 0"] --> B{"lo < hi?"}
    B -- "Sai" --> C["Trả về (None, steps)"]
    B -- "Đúng" --> D["steps += 1<br/>total = price[lo] + price[hi]"]
    D --> E{"total == budget?"}
    E -- "Đúng" --> F["Trả về ((lo, hi), steps)"]
    E -- "Sai" --> G{"total > budget?"}
    G -- "Đúng" --> H["hi -= 1"]
    G -- "Sai" --> I["lo += 1"]
    H --> B
    I --> B
```

## 3. Chạy tay ngân sách 1310

Danh sách phòng sau khi gọi `sort_rooms(rooms)`:
`[0: ("P102", 450), 1: ("P305", 520), 2: ("P204", 610), 3: ("P101", 700), 4: ("P407", 780), 5: ("P306", 890), 6: ("P203", 950)]`

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (`P102`, 450) | 6 (`P203`, 950) | 1400 | `1400 > 1310` | `hi -= 1` (6 → 5) |
| 2 | 0 (`P102`, 450) | 5 (`P306`, 890) | 1340 | `1340 > 1310` | `hi -= 1` (5 → 4) |
| 3 | 0 (`P102`, 450) | 4 (`P407`, 780) | 1230 | `1230 < 1310` | `lo += 1` (0 → 1) |
| 4 | 1 (`P305`, 520) | 4 (`P407`, 780) | 1300 | `1300 < 1310` | `lo += 1` (1 → 2) |
| 5 | 2 (`P204`, 610) | 4 (`P407`, 780) | 1390 | `1390 > 1310` | `hi -= 1` (4 → 3) |
| 6 | 2 (`P204`, 610) | 3 (`P101`, 700) | 1310 | `1310 == 1310` | Dừng → `((2, 3), 6)` |

Kết quả: `Ngân sách 1310: P204 (610) + P101 (700), 6 bước`.

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

- **Lập luận khi `total > budget`:**
  Tại thời điểm đang xét đoạn `[lo..hi]`, phòng `lo` là phòng có giá **nhỏ nhất** còn lại và phòng `hi` là phòng có giá **lớn nhất** còn lại. Với mọi phòng `k` nằm trong đoạn `lo <= k < hi`, ta luôn có `price[k] >= price[lo]`, nên `price[k] + price[hi] >= price[lo] + price[hi] > budget`. Như vậy, phòng `hi` ghép với phòng rẻ nhất còn lại đã vượt ngân sách thì ghép với bất kỳ phòng nào khác còn lại cũng đều vượt ngân sách. Do đó phòng `hi` chắc chắn không thể thuộc cặp hợp lệ nào và ta có thể loại bỏ nó (`hi -= 1`) mà không bỏ sót nghiệm.
  *(Tương tự, khi `total < budget`, phòng `lo` ghép với phòng đắt nhất còn lại `hi` vẫn chưa đủ ngân sách nên ghép với mọi phòng còn lại đều thiếu → loại `lo` bằng `lo += 1`.)*
- **Câu phụ thuộc vào dữ liệu đã xếp:** Câu *"với mọi `k` trong `[lo..hi)`, `price[k] >= price[lo]`"* (tức `lo` là rẻ nhất và `hi` là đắt nhất trong đoạn còn lại) chỉ đúng khi danh sách đã được xếp tăng dần theo giá.
- **Ví dụ 3 phòng chưa xếp cho kết quả sai:**
  Cho `rooms = [("P1", 600), ("P2", 900), ("P3", 500)]` (chưa xếp) và `budget = 1500`. Cặp đúng là `P1 (600) + P2 (900) = 1500`.
  Nếu gọi thẳng `find_pair(rooms, 1500)`:
  - Bước 1: `lo = 0` (`600`), `hi = 2` (`500`), tổng `= 1100 < 1500` → dịch `lo` lên `1` (loại nhầm `P1 (600)`).
  - Bước 2: `lo = 1` (`900`), `hi = 2` (`500`), tổng `= 1400 < 1500` → dịch `lo` lên `2`.
  - Dừng (`lo == hi == 2`) và trả về `(None, 2)` — bỏ sót cặp `P1 + P2`.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 & 2 (chưa xếp, giữ nguyên gốc):** `pair_rooms(ROOMS, 1310)` và kiểm tra `ROOMS[0]` | `"Ngân sách 1310: P204 (610) + P101 (700), 6 bước"`, `ROOMS[0] == ('P101', 700)` | `"Ngân sách 1310: P204 (610) + P101 (700), 6 bước"`, `ROOMS[0] == ('P101', 700)` |
| **Bẫy 3a (một phòng, không tự ghép):** `pair_rooms([("P501", 700)], 1400)` | `"Ngân sách 1400: không ghép được, 0 bước"` | `"Ngân sách 1400: không ghép được, 0 bước"` |
| **Bẫy 3b (hai phòng cùng giá, mã nhỏ trước):** `pair_rooms([("P502", 700), ("P501", 700)], 1400)` | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"` | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"` |
| **Bẫy 4a (không có cặp khớp):** `pair_rooms(ROOMS, 1040)` | `"Ngân sách 1040: không ghép được, 6 bước"` | `"Ngân sách 1040: không ghép được, 6 bước"` |
| **Bẫy 4b (khách sạn hết phòng / rỗng):** `pair_rooms([], 1400)` | `"Ngân sách 1400: không ghép được, 0 bước"` | `"Ngân sách 1400: không ghép được, 0 bước"` |
| **Bẫy 5 (dữ liệu lớn 20.000 phòng, 100 ngân sách):** `pair_many(big_rooms, [10**9]*99 + [3])` | 100 dòng; dòng đầu `"không ghép được, 19999 bước"`; dòng cuối ghép `P00000 (1) + P00001 (2)`; xong < 2s, gọi `sort_rooms` 1 lần | 100 dòng; dòng đầu `"Ngân sách 1000000000: không ghép được, 19999 bước"`; dòng cuối `"Ngân sách 3: P00000 (1) + P00001 (2), 19999 bước"`; chạy ~0.63s; `test_pair_many_chi_xep_mot_lan` đạt |

## 6. Độ phức tạp

Gọi $n$ là số phòng và $q$ là số ngân sách cần đối chiếu.

- **`pair_many` (xếp một lần + hai con trỏ):**
  - **Thời gian:** $O(n \log n + q \cdot n)$ — sắp xếp bản sao `sorted_rooms` đúng 1 lần tốn $O(n \log n)$; mỗi ngân sách trong $q$ yêu cầu chạy `find_pair` tối đa $n - 1$ bước nên tốn $O(n)$, tổng cho $q$ yêu cầu là $O(q \cdot n)$.
  - **Bộ nhớ phụ:** $O(n)$ cho bản sao danh sách đã xếp; mỗi lượt `find_pair` chỉ dùng $O(1)$ bộ nhớ phụ (3 biến nguyên `lo`, `hi`, `steps`) nên không tốn thêm từ điển theo từng yêu cầu.
- **So với xếp lại trong từng yêu cầu (`pair_rooms` gọi lặp lại $q$ lần):**
  - Tốn $O(q \cdot n \log n)$ thời gian (phải sắp xếp lại $q$ lần giống hệt nhau). Với $n = 20{,}000, q = 100$, chi phí sắp xếp tăng gấp 100 lần so với xếp một lần.
- **So với vét cạn (hai vòng lặp lồng nhau cho từng ngân sách):**
  - Tốn $O(q \cdot n^2)$ thời gian (dù bộ nhớ phụ chỉ $O(1)$). Với $n = 20{,}000, q = 100$, số phép cộng/so sánh lên tới $100 \times \frac{20{,}000 \times 19{,}999}{2} \approx 2 \times 10^{10}$, hoàn toàn không thể chạy xong trong 2 giây; trong khi `pair_many` chỉ tốn tối đa khoảng $20{,}000 \log_2(20{,}000) + 100 \times 20{,}000 \approx 2{,}3 \times 10^6$ thao tác.
