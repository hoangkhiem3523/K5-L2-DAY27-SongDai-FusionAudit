# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` frame 8–19 lệch `1.10 deg` (~19–29 px cả xe đỗ lẫn xe chạy) → `SNS` |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` frame 0–9: xe đỗ khớp (`2.1 px`), xe chạy lệch mạnh (`moving-static = 9.7 px`) → `SNS`/`PRC` |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 5` frame 0–19 (`l=9.50, w=1.77, h=1.50 m`) hộp kéo dài bất thường → `LBL` |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `track 3` frame 10–19 dài tăng +25% (thừa ~50 cm đầu/đuôi so với LiDAR) → `LBL` |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `track 2` frame 6–9 lật hướng 180° → `LBL` |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | `track 4` & `track 6` frame 11–12 nhảy `84 m/s` do hoán đổi ID (ID swap) → `LBL` |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 90` frame 4–11 có `< 10` điểm LiDAR (box ma / ghost) → `LBL`/`MDL` |
| **Tổng** | **seq 01–04** | **8** | **8** | **8** | **0** | **8/8** | Mỗi luật có < 3 cờ nên nhóm đã xác nhận 100% số cờ báo trên `sequence_01..04` |

## Sequence sạch và đánh giá ngưỡng (`sequence_02`)

- **`sequence_02` có 0 cờ báo.** Nhóm đã kiểm tra phân bố trong `ket-qua/track_health_02.csv` và bảng độ lệch hình chiếu theo camera bên dưới: toàn bộ 10 track có `size_cv = 0.0`, `max_yaw_jump_deg = 0.0`, `speed_ms` ổn định (xe đỗ ≤ `0.75 m/s`, xe chạy ≤ `13.36 m/s`), độ lệch hình chiếu trung vị trên cả 3 camera chỉ từ `1.6` đến `3.1 px` (chênh lệch xe chạy − xe đỗ tối đa `+1.5 px`, rất xa ngưỡng `6.0 px` và `0.5° ≈ 9 px`).
- **Kết luận về ngưỡng:** `sequence_02` là sequence sạch thật sự, không phải do ngưỡng đặt quá lỏng. Nhóm giữ nguyên bộ ngưỡng trong `ket-qua/thresholds.yaml` (đã siết `moving_speed_ms: 2.0` và `v_max_car_ms: 40` theo phân bố thực tế 4 sequence, giữ nguyên tiêu chí lô `calib_deg: 0.5`).

## Phân biệt đồng bộ và calibration (Bảng xe đỗ / xe chạy theo camera · Nhánh B)

Phân biệt bằng so sánh độ lệch trung vị (`px`, với `fx = fy = 1000 px`, `0.5° ≈ 9 px`) giữa nhóm xe đỗ (`speed_ms ≤ 2.0 m/s`) và xe chạy (`speed_ms > 2.0 m/s`):

| Sequence | Camera | Trung vị xe đỗ (px) | Trung vị xe chạy (px) | Chênh chạy − đỗ (px) | Chữ ký lỗi & kết luận |
| --- | --- | ---: | ---: | ---: | --- |
| `sequence_01` | `cam01` | 2.4 | 2.0 | -0.4 | Khớp bình thường |
| `sequence_01` | **`cam03`** | **15.8** | **13.3** | -2.6 | **Calibration (`SNS`)**: cả xe đỗ lẫn xe chạy đều lệch mạnh từ frame 8–19 (`1.10°`) |
| `sequence_01` | `cam05` | 2.4 | 2.2 | -0.3 | Khớp bình thường |
| `sequence_02` | `cam01` | 1.7 | 2.3 | +0.6 | Sạch |
| `sequence_02` | `cam03` | 1.6 | 3.1 | +1.5 | Sạch |
| `sequence_02` | `cam05` | 2.1 | 2.5 | +0.4 | Sạch |
| `sequence_03` | `cam01` | 2.2 | 1.7 | -0.5 | Khớp bình thường |
| `sequence_03` | `cam03` | 2.1 | 2.2 | +0.2 | Khớp bình thường |
| `sequence_03` | **`cam05`** | **2.1** | **9.6** | **+7.5** | **Đồng bộ thời gian (`SNS`/`PRC`)**: xe đỗ khớp, chỉ xe chạy lệch (đoạn frame 0–9 chênh `9.7 px`) |
| `sequence_04` | `cam01` | 2.6 | 2.1 | -0.5 | Khớp bình thường |
| `sequence_04` | `cam03` | 1.8 | 2.9 | +1.1 | Khớp bình thường |
| `sequence_04` | `cam05` | 3.1 | 2.3 | -0.8 | Khớp bình thường |

- **Tóm tắt đối chiếu trực tiếp:**
  - **Calibration (`sequence_01`, `cam03`, frame `8–19`):** xe đỗ `track 4` lệch `19.8 px` (tại frame 10), xe chạy `track 7` lệch `20.5 px` (cùng lệch mạnh như nhau → lỗi góc đặt camera `SNS`).
  - **Đồng bộ (`sequence_03`, `cam05`, frame `0–9`):** nhóm xe đỗ khớp (`2.1 px`), nhóm xe chạy lệch `9.6 px` (chênh `9.7 px` trong đoạn frame `0–9` → lỗi lệch thời gian `SNS`/`PRC`).
