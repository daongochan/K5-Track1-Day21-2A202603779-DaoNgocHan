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

- **5 ca đại diện chọn để soát chéo:** `A03`, `A14`, `A15`, `A17`, `A20` (đại diện cho 3 nhóm nặng `ambiguous`, `failure_prone` và ca tuyến chéo `out_of_scope`).
- **Trạng thái hiện tại:** Chưa trao đổi trực tiếp với bạn cùng bàn trong phiên thực hiện cá nhân; cần đối chiếu 5 ca trên với bạn học cùng lớp và bổ sung tỷ lệ khớp `x/5` cùng các điểm bất đồng (nếu có) trước hạn nộp LMS để hoàn thiện mục soát chéo.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Đã xử lý dứt điểm toàn bộ 4 ca gắn cờ `NEEDS_REVIEW` (`A14`, `A15`, `A18`, `A20`) — không còn ca nào chưa rõ đáp án trong `ngay-21/2-dataset.csv`.
- Đã cập nhật bổ sung 3 quy tắc rõ ràng vào mục **Quy tắc bổ sung đã chốt sau khi soát dataset** trong `ngay-21/1-task.md`:
  1. Thiếu `from` hoặc `to` thì không đối chiếu được lịch chạy của tuyến → để trống `time` (và đưa `time` vào `missing` nếu `dat_ve`).
  2. Chỉ điền `time` khi khách nêu giờ cụ thể; không tự quy đổi từ buổi (`sáng`, `trưa`, `chiều`, `tối`).
  3. Tuyến chéo giữa hai điểm hợp lệ (`Đà Nẵng → Sa Pa`) gán `intent = ngoai_pham_vi` nhưng vẫn trích `from`, `to`.
