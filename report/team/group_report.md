# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- **Tên nhóm:** SongDai (`K5-L2`)
- **Nhánh thực hiện:** B (Vững — bộ ngưỡng dựa trên phân bố 4 sequence + bảng độ lệch trung vị xe đỗ/xe chạy theo từng camera)
- **Repo nhóm:** `K5-L2-DAY27-SongDai-FusionAudit` (tag khóa ngưỡng: `lock-d27` tại commit `77071ad`)
- **Danh sách thành viên, MSSV và phân công vai:** xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định (`sequence_01..04`)

- **Bảng ngưỡng đã khóa tại tag `lock-d27`:** xem [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml)
  - Giữ nguyên tiêu chí lô `calib_deg: 0.5` (~9 px tại `fx = fy = 1000 px`).
  - Tinh chỉnh theo phân bố thực tế 41 track trên 4 sequence: `moving_speed_ms: 2.0` (tách cụm xe đỗ `≤ 0.75 m/s` và xe chạy `≥ 6.77 m/s`), `v_max_car_ms: 40` (~3× vận tốc tối đa hợp lệ `13.36 m/s`), `size_cv: 0.05` (tách nhiễu nhẹ `0.021` khỏi lỗi drift `0.111`), `moving_px: 6.0`, `yaw_jump_deg: 120`, `calib_min_frames: 3`, `no_support_frames: 3`.
- **Kết quả kiểm định trên `sequence_01..04`:** xem [ket-qua/check_report.md](../../ket-qua/check_report.md)
  - Tổng số cờ phát hiện: **8 cờ**, đã xác nhận bằng mắt **8/8** (**Precision = 8/8**, 0 cờ sai):
    - `sequence_01`: `calib_step` trên `cam03` frame `8–19` (`1.10 deg`, đỗ `15.8 px` / chạy `13.3 px` → **`SNS`**); `size_drift` trên `track 3` frame `10–19` (`+25%`, thừa ~50 cm → **`LBL`**).
    - `sequence_02`: **0 cờ** (độ lệch 3 camera chỉ `1.6–3.1 px`, `size_cv = 0.0`, `max_yaw_jump_deg = 0.0` → sequence sạch thật, ngưỡng không quá lỏng).
    - `sequence_03`: `moving_only` trên `cam05` frame `0–9` (đỗ `2.1 px` khớp, chạy `9.6 px`, chênh `9.7 px` → **`SNS`/`PRC`**); `yaw_flip` trên `track 2` frame `6–9` (lật 180° → **`LBL`**); `implied_speed` trên `track 4` & `track 6` frame `11–12` (`84 m/s`, ID swap → **`LBL`**).
    - `sequence_04`: `size_plausible` trên `track 5` frame `0–19` (`l = 9.50 m` quá dài → **`LBL`**); `no_support` trên `track 90` frame `4–11` (`< 10 pts`, box ma không có xe thật → **`LBL`/`MDL`**).
- **Quỹ lượt mở ảnh đã dùng:** **9 / 30 lượt** (7 lượt cho `seq 01, 03, 04` + 2 lượt cho `seq 05`, không vượt quá 3 lượt/track và 10 lượt/sequence; chi tiết trong `ket-qua/audit_log.csv`).

## 3. Kết quả sequence kiểm tra (`sequence_05`)

Chạy **đúng 1 lần** sau tag `lock-d27` với ngưỡng đã khóa, xuất [ket-qua/flags_holdout.csv](../../ket-qua/flags_holdout.csv) — bắt được **3 cờ**, xác nhận bằng mắt trên CVAT `v2.85.0` đúng **3/3**:

1. **`calib_step` (`cam01`, frame `12–19`, `0.75 deg`):** Hình chiếu trên `cam01` nhảy từ `1–5 px` (frame 0) lên `11–22 px` ở **cả xe đỗ lẫn xe chạy** từ frame 12 → lỗi **Calibration (`SNS`)**.
2. **`implied_speed` (`track 3` `95 m/s` & `track 8` `91 m/s`, frame `14–15`):** Đối chiếu frame 14 → 15 xác nhận `track 3` và `track 8` **hoán đổi ID (ID swap)** cho nhau → lỗi **Người gán nhãn (`LBL`)**.
3. `cam03` (`2.3–2.6 px`) và `cam05` (`2.1–2.2 px`) sạch, không có lỗi đồng bộ hay calibration.

## 4. Quyết định bàn giao và điều kiện (theo đơn vị nhỏ nhất)

Tổng hợp từ `ket-qua/qc6.csv` và `ket-qua/decision.md`:

| Sequence | Đơn vị nhỏ nhất | Quyết định | Mã gốc | Bằng chứng (con số) | Điều kiện mở lại / nghiệm thu |
| --- | --- | --- | :---: | --- | --- |
| `sequence_01` | `cam03` (frame `8–19`) | **Rework** | `SNS` | `calib_step = 1.10°` (đỗ `15.8 px`, chạy `13.3 px`) | Hiệu chỉnh lại ngoại tham số `cam03` từ frame 8 sao cho độ lệch trung vị `< 0.5°` (~9 px) |
| `sequence_01` | `track 3` (frame `10–19`) | **Rework** | `LBL` | `size_drift = +25%` (`size_cv = 0.111`), thừa ~50 cm | Gán lại chiều dài `track 3` ôm khít LiDAR (`size_cv < 0.05`) |
| `sequence_01` | `cam01`, `cam05` (các track còn lại) | **Release** | — | Độ lệch `2.0–2.4 px`, 0 cờ | Đạt chuẩn bàn giao |
| `sequence_02` | Cả 3 camera (`cam01`, `cam03`, `cam05`) | **Release** | — | 0 cờ; độ lệch `1.6–3.1 px`, `size_cv = 0.0` | Đạt chuẩn bàn giao |
| `sequence_03` | `cam05` (frame `0–9`) | **Rework** | `SNS`/`PRC` | `moving_only`: đỗ `2.1 px`, chạy `9.6 px` (chênh `9.7 px`) | Căn chỉnh lại đồng bộ timestamp `cam05` frame 0–9 sao cho chênh chạy−đỗ `< 6.0 px` |
| `sequence_03` | `track 2` (f `6–9`), `track 4 & 6` (f `11–12`) | **Rework** | `LBL` | `yaw_flip = 180°`; `implied_speed = 84 m/s` (ID swap) | Sửa hướng `track 2` (xoay lại 180°) và gán lại đúng ID `track 4 & 6` từ frame 11 (`v < 40 m/s`) |
| `sequence_03` | `cam01`, `cam03` (các track còn lại) | **Release** | — | Độ lệch `1.7–2.2 px` | Đạt chuẩn bàn giao |
| `sequence_04` | `track 5` (f `0–19`), `track 90` (f `4–11`) | **Rework** | `LBL`/`MDL` | `track 5`: `l = 9.50 m`; `track 90`: `< 10 pts` (box ma) | Co lại hộp `track 5` khớp LiDAR (`l ∈ [3.0, 6.0] m`) và xóa box ma `track 90` |
| `sequence_04` | `cam01`, `cam03`, `cam05` (calibration/sync) | **Release** | — | Độ lệch `1.8–3.1 px`, không lệch calib/sync | Đạt chuẩn bàn giao sau khi sửa 2 track nhãn |
| `sequence_05` | `cam01` (frame `12–19`) | **Rework** | `SNS` | `calib_step = 0.75°` (đỗ & chạy lệch `11–22 px`) | Hiệu chỉnh lại ngoại tham số `cam01` từ frame 12 đạt `< 0.5°` (~9 px) |
| `sequence_05` | `track 3` & `track 8` (frame `14–15`) | **Rework** | `LBL` | `implied_speed = 95 / 91 m/s` (ID swap f 14→15) | Khôi phục đúng track ID cho `track 3` và `track 8` từ frame 14 (`v < 40 m/s`) |
| `sequence_05` | `cam03`, `cam05` (các track còn lại) | **Release** | — | Độ lệch `2.1–2.6 px`, 0 cờ | Đạt chuẩn bàn giao |

## 5. Tổng hợp đóng góp và slide trình bày

- **Slide trình bày (5 slide, không dán ảnh dữ liệu):** [ket-qua/present.pdf](../../ket-qua/present.pdf).
- **Báo cáo cá nhân & Exit ticket (3 câu):** xem từng tệp `report/team/<MSSV>_<HoTen>.md` cho đủ 5 thành viên trong `TEAM.md`.
