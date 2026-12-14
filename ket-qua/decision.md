# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | `cam03` (frame 8–19) | Rework | `calib_step = 1.10 deg` (> tiêu chí lô `0.5 deg` / ~9 px), `checked=yes, correct=yes` | Mã `SNS`: Hiệu chỉnh lại ngoại tham số `cam03` từ frame 8–19 và kiểm lại độ lệch trung vị < 9 px trên cả xe đỗ lẫn xe chạy. |
| sequence_01 | `track 3` (frame 10–19) | Rework | `size_drift = 25%` so với các frame đầu (`size_cv = 0.1111 > 0.05`), `checked=yes, correct=yes` | Mã `LBL`: Gán lại kích thước cuboid `track 3` đoạn frame 10–19 cho ổn định (`size_cv < 0.05`). |
| sequence_01 | `cam01`, `cam05` (trừ `track 3`) | Release | 0 cờ calibration/đồng bộ | Không cần điều kiện bổ sung. |
| sequence_02 | Toàn bộ `cam01`, `cam03`, `cam05` | Release | 0 cờ trên cả 6 luật (`flags_02.csv` rỗng) | Đạt toàn bộ ngưỡng lô; không cần điều kiện bổ sung. |
| sequence_03 | `cam05` (frame 0–9) | Rework | `moving_only`: độ lệch xe chạy − xe đỗ = `9.7 px` (> ngưỡng `6.0 px`) | Mã `SNS` / `PRC`: Đồng bộ lại timestamp `cam05`–LiDAR đoạn frame 0–9 và kiểm lại chênh lệch xe chạy − xe đỗ < 6.0 px. |
| sequence_03 | `track 2` (frame 6–9) | Rework | `yaw_flip`: bước nhảy góc hướng `180.0 deg` (> ngưỡng `120 deg`) | Mã `LBL`: Sửa lại hướng yaw (đảo ngược 180°) cho `track 2` ở frame 6–9. |
| sequence_03 | `track 4` & `track 6` (frame 11–12) | Rework | `implied_speed = 84 m/s` (> ngưỡng `40 m/s`) trên cả 2 track tại cùng cặp frame 11–12 (ID swap) | Mã `LBL`: Gán lại đúng `track_id` cho `track 4` và `track 6` từ frame 11–12 trở đi, đảm bảo tốc độ suy diễn < 40 m/s. |
| sequence_03 | `cam01`, `cam03` (trừ `track 2, 4, 6`) | Release | 0 cờ calibration/đồng bộ | Không cần điều kiện bổ sung. |
| sequence_04 | `track 5` (frame 0–19) | Rework | `size_plausible`: `l = 9.50 m` (ngoài khoảng xe con `[3.0, 6.0] m`), 2 đầu hộp rỗng không có điểm LiDAR (`checked=yes, correct=yes`) | Mã `LBL`: Thu gọn chiều dài cuboid `track 5` ôm khít cụm điểm LiDAR xe con (~4.5 m) suốt frame 0–19. |
| sequence_04 | `track 90` (frame 4–11) | Rework | `no_support`: `< 10 pts` LiDAR suốt 8 frame (`4..11`), box ma không có xe thật trên ảnh (`checked=yes, correct=yes`) | Mã `MDL` / `LBL`: Xóa toàn bộ cuboid `track 90` ở frame 4–11. |
| sequence_04 | `cam01`, `cam03`, `cam05` (trừ `track 5, 90`) | Release | 0 cờ calibration/đồng bộ; các track hợp lệ có `median_residual_px` trong `1.5–4.4 px` | Không cần điều kiện bổ sung. |
| sequence_05 | `cam01` (frame 12–19) | Rework | `calib_step = 0.75 deg` (> tiêu chí lô `0.5 deg`), xe đỗ và xe chạy đều lệch ~12–22 px trên `cam01` (`checked=yes, correct=yes`) | Mã `SNS`: Hiệu chỉnh lại ngoại tham số `cam01` từ frame 12–19 và kiểm lại độ lệch trung vị < 9 px trên cả xe đỗ lẫn xe chạy. |
| sequence_05 | `track 3` & `track 8` (frame 14–15) | Rework | `implied_speed = 95 m/s` (track 3) và `91 m/s` (track 8) (> ngưỡng `40 m/s`) tại cùng cặp frame 14–15, xác nhận ID swap trên CVAT (`checked=yes, correct=yes`) | Mã `LBL`: Gán lại đúng `track_id` cho `track 3` và `track 8` từ frame 14–15 trở đi, đảm bảo tốc độ suy diễn < 40 m/s. |
| sequence_05 | `cam03`, `cam05` (trừ `track 3, 8`) | Release | 0 cờ calibration/đồng bộ trên `cam03` và `cam05` | Không cần điều kiện bổ sung. |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
