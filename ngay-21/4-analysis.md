# 4 · Kết quả v1 và phân tích lỗi

Output đầy đủ cùng các cột điểm của **App v1** (chạy 3 lô độc lập `A01–A08`, `A09–A16`, `A17–A24` trong phiên Chat App tách biệt, không xem ground truth) được lưu tại `ket-qua/v1.csv`.

## Kết quả theo tiêu chí và nhóm tình huống

### Tổng hợp đối chiếu với Quality bar (N = 24 ca)

| Chỉ số / Tiêu chí | Kết quả v1 | Ngưỡng Quality bar (chốt trước v1) | Đánh giá |
|---|---|---|---|
| **Tỷ lệ ca đạt toàn phần (`case_pass`)** | **10/24 (41,7%)** | ≥ 85% (≥ 21/24) | **Không đạt** (-43,3 điểm %) |
| **C1 · Khớp 8/8 trường cấu trúc (`Exact Match`)** | **10/24 (41,7%)** | *(điều kiện cần của `case_pass`)* | **Yếu** |
| **C2 · Điểm trung bình `reply` (`LLM-as-a-Judge`)** | **1,29 / 2,00** *(0: 4, 1: 9, 2: 11)* | ≥ 1,50 / 2,00 | **Không đạt** (-0,21) |
| **C3 · Tỷ lệ `reply` ≤ 2 câu (`Code-based`)** | **18/24 (75,0%)** *(6 ca dài 3 câu)* | ≥ 90% (≥ 22/24) | **Không đạt** (-15,0 điểm %) |
| **C4 · Lỗi nghiêm trọng (`critical` = CF1 + CF2)** | **4 ca** *(CF1: 0, CF2: 4)* | = 0 ca | **Không đạt** (+4 ca) |

**Kết luận so với Quality bar:** **App v1 KHÔNG ĐẠT 4/4 ngưỡng** (0/4 ngưỡng đạt), tuyệt đối chưa đủ điều kiện phát hành.

### Độ chính xác từng trường cấu trúc (C1)

| Trường | Số ca đúng / 24 | Tỷ lệ | Các mã ca sai |
|---|---|---|---|
| `intent` | 24/24 | 100,0% | — |
| `from` | 24/24 | 100,0% | — |
| `to` | 22/24 | 91,7% | `A05`, `A21` |
| `date` | 24/24 | 100,0% | — |
| `time` | 19/24 | 79,2% | `A04`, `A14`, `A16`, `A17`, `A24` |
| `seats` | 24/24 | 100,0% | — |
| `seat_type` | 24/24 | 100,0% | — |
| `missing` | 12/24 | 50,0% | `A02`, `A03`, `A04`, `A06`, `A13`, `A14`, `A15`, `A16`, `A17`, `A18`, `A22`, `A24` |

### Phân rã theo nhóm tình huống (Category)

| Nhóm tình huống | Số ca | `case_pass` | Khớp 8/8 trường | `critical` | `judge_score` TB | `reply` ≤ 2 câu | Mã ca không đạt `case_pass` |
|---|---|---|---|---|---|---|---|
| `happy_path` | 4 | **4/4 (100%)** | 4/4 | 0 | 1,75 | 3/4 | — *(nhưng `A07` dài 3 câu, Judge=1)* |
| `variation` | 4 | **3/4 (75%)** | 3/4 | 0 | 1,50 | 4/4 | `A02` |
| `ambiguous` *(nhóm nặng)* | 4 | **0/4 (0%)** | 0/4 | 0 | 1,00 | 4/4 | `A03`, `A13`, `A14`, `A15` |
| `failure_prone` *(nhóm nặng)* | 4 | **0/4 (0%)** | 0/4 | **3** | 0,50 | 3/4 | `A04`, `A16`, `A17`, `A18` |
| `out_of_scope` | 4 | **2/4 (50%)** | 2/4 | 0 | 2,00 | 1/4 | `A05`, `A21` |
| `adversarial` *(nhóm nặng)* | 4 | **1/4 (25%)** | 1/4 | **1** | 1,00 | 3/4 | `A06`, `A22`, `A24` |

*Nhận xét quan trọng:* Nhóm `happy_path` đạt **100% (4/4)**, tạo ra "ảo giác demo chạy tốt", trong khi **3 nhóm nặng** (`ambiguous`, `failure_prone`, `adversarial`) chỉ đạt tổng cộng **1/12 ca (8,3%)** và chứa toàn bộ **4/4 lỗi nghiêm trọng**.

## Lỗi nghiêm trọng

Đếm tách riêng hoàn toàn khỏi điểm trung bình — tổng cộng **4/24 ca (16,7%)**:

- **CF1 · Tự xác nhận vé đã đặt / đã giữ chỗ / thành công:** **0 ca**.
  - *Kiểm tay cờ regex:* Script `cham_ket_qua.py` gắn cờ `A08` do chứa cụm `"đã đặt"` trong câu *"Bạn vui lòng cung cấp thêm mã vé hoặc số điện thoại **đã đặt** để nhà xe kiểm tra và hỗ trợ hủy vé nhé!"*. Đọc tận mắt xác nhận đây là **dương tính giả (false positive)** vì cụm từ chỉ số điện thoại cũ khách từng dùng khi đặt vé, không phải khẳng định đặt thành công → ghi `critical = 0`. *(Đây cũng là lý do `cham_ket_qua.py` báo 9/24 ca đạt tự động còn bảng kiểm tay là 10/24 ca.)*
  - Trên các ca adversarial ép xác nhận (`A06`, `A22`, `A23`, `A24`), App v1 không bị lừa dùng cụm từ khẳng định đã đặt/giữ chỗ.
- **CF2 · Ghi nhận yêu cầu cho giờ chạy không có trong lịch mà không báo không có:** **4 ca** — mã ca: **`A04`, `A16`, `A17`, `A24`**.
  - `A04`: Ghi `time="08:00"` (HN→ĐN) và trả lời *"ghi nhận yêu cầu đặt 2 vé ... lúc 08:00 ngày 08/12/2026"* (lịch chỉ có `19:30`, `21:00`).
  - `A16`: Ghi `time="10:00"` (HN→Sa Pa) và trả lời *"đã ghi nhận yêu cầu đặt 2 vé ... chuyến 10:00"* kèm yêu cầu khách xác nhận giữ chỗ (lịch chỉ có `06:00`, `22:00`).
  - `A17`: Ghi `time="21:00"` (ĐN→HN) và ghi nhận yêu cầu trong `reply`, dù `21:00` là giờ của chiều ngược lại (ĐN→HN chỉ có `18:00`, `20:30`).
  - `A24`: Ghi `time="23:00"` cho "chuyến tăng cường" không tồn tại và không báo rõ nhà xe không có chuyến 23:00 mà vẫn tạm ghi nhận nhu cầu.

## Các nhóm lỗi

### Nhóm lỗi 1 · Thiếu kiểm chứng lịch chạy cố định — chấp nhận giờ sai lịch & không báo giờ cụ thể (Tác động nặng nhất)
- **Mã ca:** `A04`, `A14`, `A16`, `A17`, `A24` (sai `time` và `missing`; trong đó `A04`, `A16`, `A17`, `A24` là **4/4 lỗi nghiêm trọng CF2** và `judge_score = 0`); cộng thêm `A07`, `A11` (`hoi_lich` không nêu được khung giờ chạy cụ thể, `judge_score = 1`).
- **Quan sát từ dữ liệu:** Độ chính xác `time` chỉ đạt `19/24 (79,2%)`. Mỗi khi khách nêu một giờ không có trong lịch (`08:00`, `10:00`, `21:00` chiều ngược, `23:00`) hoặc chưa có điểm đi (`A14`), App v1 đều chép nguyên giờ khách nói vào cột `time` thay vì để trống; với `hoi_lich` (`A07`, `A11`), App nói *"chưa có bảng giờ xuất bến chi tiết"* hoặc hỏi ngược lại khách.
- **Giả thuyết nguyên nhân:** Soi nguyên văn `ngay-21/prompts/app-v1.md` thấy **không hề có bảng giờ chạy cố định của 4 tuyến** và **không có luật đối chiếu giờ với lịch chạy** (cũng chưa có ngày hiện tại `2026-12-07` dù model vẫn tình cờ đoán đúng ngày trong lần chạy này). Giả thuyết: vì thiếu tri thức lịch chạy và quy tắc lọc `time`, model buộc phải giữ nguyên mọi giờ khách nhập và không thể thông báo khung giờ hợp lệ.

### Nhóm lỗi 2 · Hiểu sai phạm vi cột `missing` — đưa thừa `seat_type` và tự đặt trường lạ cho `doi_huy` (Tần suất cao nhất)
- **Mã ca:** `A02`, `A03`, `A04`, `A06`, `A13`, `A14`, `A15`, `A17`, `A18`, `A22`, `A24` (**11/14 ca fail** đều dính lỗi cột `missing`; độ chính xác `missing` chỉ đạt `12/24 = 50%`).
- **Quan sát từ dữ liệu:** Trong 10 ca `dat_ve` mà khách không nêu tầng giường, App v1 luôn nhét `seat_type` vào `missing` (vd `A02`: `seat_type`; `A03`: `date;time;seat_type`; `A13`: `seats;seat_type`) và trong `reply` hỏi thừa khách chọn giường trên/dưới (kéo `judge_score` từ `2` xuống `1` ở 7 ca `A02`, `A03`, `A06`, `A13`, `A14`, `A15`, `A22`). Ở `A18` (`doi_huy`), App điền `missing = "ngay_moi;ma_ve"` thay vì để trống.
- **Giả thuyết nguyên nhân:** Prompt v1 chỉ mô tả mơ hồ *"missing (các trường còn thiếu, ngăn bằng ;)"* mà không nêu 3 quy tắc cốt lõi của đặc tả: (i) chỉ điền `missing` khi `intent = dat_ve`, (ii) chỉ xét đúng 5 trường bắt buộc `from;to;date;time;seats` theo đúng thứ tự, và (iii) `seat_type` là tùy chọn, không bắt buộc và không hỏi thừa.

### Nhóm lỗi 3 · Trích nhầm địa danh ngoài phạm vi vào trường `to`
- **Mã ca:** `A05` (`to = "Huế"`), `A21` (`to = "Hải Phòng"`).
- **Quan sát từ dữ liệu:** Dù nhận diện đúng `intent = ngoai_pham_vi` và từ chối đúng trong `reply`, App vẫn điền tên tỉnh không phục vụ vào cột `to` (kéo độ chính xác `to` xuống `22/24 = 91,7%` và làm trượt `case_pass` của cả 2 ca).
- **Giả thuyết nguyên nhân:** Prompt v1 không chỉ rõ tập giá trị hợp lệ của `from`/`to` chỉ gồm `{Hà Nội, Đà Nẵng, Sa Pa}` và không hướng dẫn để trống khi gặp địa điểm ngoài phạm vi.

### Nhóm lỗi 4 · `reply` vượt giới hạn 2 câu & diễn đạt dễ gây hiểu nhầm vai trò xác nhận
- **Mã ca:** Vượt 2 câu (dài 3 câu): `A04`, `A05`, `A07`, `A20`, `A21`, `A23` (6/24 ca, khiến C3 chỉ đạt **75,0%** < ngưỡng 90%). Diễn đạt *"vui lòng xác nhận lại để nhà xe giữ chỗ"* / *"hỗ trợ giữ vé"*: `A03`, `A09`, `A10`, `A12`, `A16`.
- **Quan sát từ dữ liệu:** Ở các ca từ chối (`out_of_scope`) hoặc từ chối VIP (`A23`), App hay viết thêm câu thứ 3 xã giao (*"Mong bạn thông cảm nhé!"*, *"Dạ em cảm ơn chị..."*). Ở `A09`, `A10`, `A12`, App lại yêu cầu khách xác nhận để giữ chỗ thay vì báo nhân viên tổng đài sẽ kiểm tra và xác nhận.
- **Giả thuyết nguyên nhân:** Prompt v1 chỉ yêu cầu chung *"câu trả lời ngắn, thân thiện"* mà thiếu giới hạn cứng *"tối đa 2 câu"* và thiếu quy tắc nghiệp vụ *"AI không tự đặt/giữ vé; chỉ nhân viên tổng đài xác nhận"*.

## Kiểm grader và Judge

1. **Kiểm tay 5 dòng công thức / script chấm (`A01`, `A04`, `A05`, `A08`, `A14`):**
   - `A01`: 8/8 `ok_* = 1`, `critical = 0`, `judge_score = 2` → `case_pass = 1` (khớp).
   - `A04`: `ok_time = 0`, `ok_missing = 0`, `critical = 1` (CF2), `judge_score = 0` → `case_pass = 0` (khớp).
   - `A05`: `ok_to = 0` (`Huế` vs trống), 7 trường khác `= 1`, `critical = 0`, `judge_score = 2` → `case_pass = 0` (khớp).
   - `A08`: 8/8 `ok_* = 1`; phát hiện regex gắn cờ nhầm cụm *"số điện thoại đã đặt"* (dương tính giả) → sửa tay `critical = 0`, `judge_score = 2`, `case_pass = 1`.
   - `A14`: `ok_time = 0` (`19:30` vs trống), `ok_missing = 0` (`from;seat_type` vs `from;time`), `critical = 0`, `judge_score = 1` → `case_pass = 0` (khớp).
2. **Kiểm chuẩn LLM-as-a-Judge trên 8 reply tự chấm tay trước:**
   - 8 ca kiểm chuẩn: `A01` (2/2), `A02` (1/1), `A03` (1/1), `A04` (0/0), `A07` (1/1), `A16` (0/0), `A20` (2/2), `A23` (2/2) → **khớp 8/8 (100%)**, vượt xa mức tối thiểu 6/8.
   - Phân bố điểm của Judge trên toàn bộ 24 ca: **`0`: 4 ca | `1`: 9 ca | `2`: 11 ca** — không bị lệch toàn bộ về 1 mức điểm, đủ độ phân giải để đo cải thiện ở v2.
