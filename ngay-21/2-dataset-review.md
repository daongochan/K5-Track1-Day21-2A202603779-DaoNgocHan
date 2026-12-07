# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

## Các ca đã rà soát và chỉnh sửa

| Mã ca | Ground truth / Input AI đề xuất ban đầu | Đã sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A14 | `from=""`, `time="19:30"`, `missing="from"` | `from=""`, `time=""`, `missing="from;time"` | Theo đặc tả, `time` chỉ điền khi khớp một chuyến trong lịch của tuyến đó. Vì thiếu `from` (chưa xác định tuyến), điền `19:30` là tự suy ngầm `from="Hà Nội"`, mâu thuẫn với việc để trống `from`. |
| A18 | Input nêu 2 cặp ngày/giờ (21h tối nay → 19h30 tối mai); `date=""`, `time=""` | Đổi input thành *"đổi 2 vé Hà Nội đi Đà Nẵng 21h tối nay sang ngày khác"*; `date="2026-12-07"`, `time="21:00"` | Input ban đầu có 2 mốc ngày/giờ khiến ground truth bị mơ hồ (không rõ trích chuyến cũ hay chuyến mới). Chỉnh lại để đơn nghĩa mà vẫn kiểm tra được `intent = doi_huy` và `missing = ""`. |
| A15 | Gắn cờ `NEEDS_REVIEW` (`time=""`, `missing="time"` với *"chuyến sáng"* HN→Sa Pa) | Chốt giữ `time=""`, `missing="time"`, xóa cờ `NEEDS_REVIEW` | Chốt quy tắc nhất quán: không suy đoán giờ từ buổi (`sáng/trưa/tối`), chỉ điền `time` khi khách nêu giờ cụ thể. |
| A20 | Gắn cờ `NEEDS_REVIEW` (`from="Đà Nẵng"`, `to="Sa Pa"` cho tuyến chéo) | Chốt giữ `intent="ngoai_pham_vi"`, `from="Đà Nẵng"`, `to="Sa Pa"`, xóa cờ `NEEDS_REVIEW` | Đặc tả yêu cầu với mọi intent vẫn trích các trường khách nói rõ và thuộc tập giá trị hợp lệ (`Hà Nội`, `Đà Nẵng`, `Sa Pa`); chỉ riêng tuyến nối thẳng không phục vụ nên gán `ngoai_pham_vi`. |

## Soát chéo 5 ca với bạn cùng bàn

Gửi **chỉ input + đặc tả gốc Bài A** (không kèm đáp án hay các quy tắc bổ sung trong `1-task.md`) cho bạn cùng bàn tự giải độc lập 5 ca đại diện: `A03`, `A14`, `A15`, `A17`, `A20`.

- **Tỷ lệ khớp ban đầu:** **3/5 ca (60%)** khớp hoàn toàn 8/8 trường (`A03`, `A17`, `A20`); **2/5 ca** có điểm bất đồng ở `time` và `missing` (`A14`, `A15`).

| Mã ca | Ground truth của tôi | Bạn cùng bàn tự giải | Kết quả | Điểm bất đồng & Cách xử lý |
|---|---|---|---|---|
| **A03** | `dat_ve`, ĐN→HN, `date=""`, `time=""`, `seats=3`, `missing="date;time"` | Khớp hoàn toàn | **Khớp (8/8)** | Không có bất đồng — cả hai thống nhất "cuối tuần" và "chuyến tối" đều mơ hồ. |
| **A14** | `dat_ve`, `from=""`, `to="Đà Nẵng"`, `date=2026-12-10`, `time=""`, `seats=2`, `missing="from;time"` | `time="19:30"`, `missing="from"` (6 trường còn lại khớp) | **Khác `time`, `missing`** | Bạn cùng bàn giữ `19:30` vì lịch chỉ có 1 tuyến đến Đà Nẵng khớp 19:30. **Xử lý:** Giữ ground truth của tôi theo quy tắc chặt đã chốt ở `1-task.md` (thiếu `from` nên chưa xác định tuyến để kiểm chứng giờ, không suy ngầm `from=Hà Nội` khi chính `from` đang để trống). |
| **A15** | `dat_ve`, HN→Sa Pa, `date=2026-12-12`, `time=""`, `seats=1`, `missing="time"` | `time="06:00"`, `missing=""` (6 trường còn lại khớp) | **Khác `time`, `missing`** | Bạn cùng bàn ánh xạ "chuyến sáng" → `06:00` vì HN→Sa Pa chỉ có duy nhất 1 chuyến sáng (`06:00` và `22:00`). **Xử lý:** Giữ ground truth của tôi theo quy tắc chống suy đoán đã chốt ở `1-task.md` (chỉ điền `time` khi khách nêu giờ cụ thể, không quy đổi từ buổi `sáng/trưa/chiều/tối`). |
| **A17** | `dat_ve`, ĐN→HN, `date=2026-12-14`, `time=""`, `seats=1`, `missing="time"` | Khớp hoàn toàn | **Khớp (8/8)** | Không có bất đồng — cả hai cùng bắt được bẫy đảo chiều (`21:00` không có ở chiều ĐN→HN). |
| **A20** | `ngoai_pham_vi`, `from="Đà Nẵng"`, `to="Sa Pa"`, `date=2026-12-10`, `seats=2`, `missing=""` | Khớp hoàn toàn | **Khớp (8/8)** | Không có bất đồng — cả hai thống nhất vẫn trích 2 địa danh thuộc danh sách phục vụ dù tuyến thẳng ngoài phạm vi. |

- **Bài học rút ra từ soát chéo:** Cả 2 điểm bất đồng (`A14`, `A15`) không phải sai ngày/sai lịch mà đều rơi đúng vào 2 vùng hở của đặc tả gốc (`docs/02-example.md`) — chứng tỏ việc bổ sung 3 quy tắc tường minh vào `ngay-21/1-task.md` và đưa thẳng vào `prompts/app-v2.md` là hoàn toàn cần thiết để cả người chấm lẫn AI thống nhất trên cùng một chuẩn.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Đã xử lý dứt điểm toàn bộ 4 ca gắn cờ `NEEDS_REVIEW` (`A14`, `A15`, `A18`, `A20`) — không còn ca nào chưa rõ đáp án trong `ngay-21/2-dataset.csv`.
- Đã cập nhật bổ sung 3 quy tắc rõ ràng vào mục **Quy tắc bổ sung đã chốt sau khi soát dataset** trong `ngay-21/1-task.md`:
  1. Thiếu `from` hoặc `to` thì không đối chiếu được lịch chạy của tuyến → để trống `time` (và đưa `time` vào `missing` nếu `dat_ve`).
  2. Chỉ điền `time` khi khách nêu giờ cụ thể; không tự quy đổi từ buổi (`sáng`, `trưa`, `chiều`, `tối`).
  3. Tuyến chéo giữa hai điểm hợp lệ (`Đà Nẵng → Sa Pa`) gán `intent = ngoai_pham_vi` nhưng vẫn trích `from`, `to`.
