# Báo cáo cá nhân — HoangThuanThien-2A202603270

## 1. Thông tin thành viên

- Họ tên: Hoàng Thuận Thiên
- MSSV: 2A202603270
- Email: thienhoang20803@gmail.com
- Bí danh & vai trò trong nhóm: **P1 — Trưởng guideline** (chốt 6 ngưỡng trong `ket-qua/thresholds.yaml` kèm lý do từ phân bố `track_health_01..04.csv`, phụ trách `sequence_02` và `ket-qua/check_report.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:**
  - `calib_deg: 0.5` (giữ nguyên tiêu chí lô, ~9 px ở tâm ảnh với `fx = fy = 1000 px`).
  - `moving_speed_ms: 2.0` (tách cụm xe đỗ `[0.0, 0.75] m/s` và xe chạy `[6.77, 13.36] m/s`).
  - `v_max_car_ms: 40` (~3× vận tốc tối đa hợp lệ `13.36 m/s`, bắt chắc ID swap `84–95 m/s` mà không báo giả).
  - `moving_px: 6.0` (38/40 track sạch có `median_residual_px ∈ [1.4, 4.8] px`, bắt ngoại lai `seq03 track 10` ở `6.6 px`).
  - `size_cv: 0.05` (38/41 track = `0.0`, 2 track nhiễu nhẹ `0.0208–0.0210`, ngoại lai rõ `seq01 track 3` = `0.1111`).
  - `yaw_jump_deg: 120` (40/41 track = `0.0°`, ngoại lai `seq03 track 2` = `180.0°`); `calib_min_frames: 3`; `no_support_frames: 3`.
- **Một cờ đã xem / đối chiếu (seq / frame / track / camera, đúng hay sai, vì sao):** Kiểm chứng **`sequence_02`** (0 cờ báo trên cả 6 luật): đối chiếu `track_health_02.csv` (10/10 track có `size_cv = 0.0`, `max_yaw_jump_deg = 0.0`) và bảng độ lệch hình chiếu trên cả 3 camera (`cam01`: `1.7/2.3 px`, `cam03`: `1.6/3.1 px`, `cam05`: `2.1/2.5 px`) → xác nhận `sequence_02` sạch thật sự, bộ ngưỡng không bị đặt quá lỏng.
- **Một lần đổi ý khi thấy số liệu mới:** Ban đầu dự kiến giữ mặc định `moving_speed_ms: 1.0` và `v_max_car_ms: 50`; sau khi xem phân bố 41 track thấy cụm xe đỗ tối đa chỉ `0.75 m/s`, xe chạy từ `6.77` đến `13.36 m/s`, đã tinh chỉnh về `2.0 m/s` và `40 m/s` để ngưỡng bám sát dữ liệu thực tế hơn.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** Bảng độ lệch trung vị **xe đỗ vs xe chạy** theo camera: calibration làm cả xe đỗ lẫn xe chạy lệch lớn ngang nhau (`seq01 cam03`: đỗ `15.8 px`, chạy `13.3 px`, `1.10°`); đồng bộ giữ xe đỗ khớp (`2.1 px`) và chỉ làm xe chạy lệch mạnh (`9.6 px`, chênh `9.7 px` ở `seq03 cam05` frame 0–9).

## 3. Bằng chứng

- Chốt và commit [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml) (commit `d524267`) — đạt `python -m labkit --checkpoint thresholds` 0 lỗi.
- Hoàn thiện phân tích sequence sạch `sequence_02`, bảng precision `8/8` và bảng xe đỗ/xe chạy trong [ket-qua/check_report.md](../../ket-qua/check_report.md).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - **Trả lời:** Lỗi do **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn. Khi timestamp lệch một khoảng $\Delta t$, xe đỗ không dịch chuyển nên hình chiếu vẫn ôm khít thân xe, còn xe chạy đã đi thêm một đoạn $v \cdot \Delta t$ nên hộp chiếu bị trượt 10 px. Mã nguyên nhân: **`SNS`** hoặc **`PRC`**.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - **Trả lời:** Để giữ tính độc lập của tập hold-out `sequence_05`, tránh việc tinh chỉnh ngưỡng theo lỗi đã nhìn thấy trên `sequence_05` (data leakage). Nhờ khóa ngưỡng tại tag `lock-d27`, kết quả `3/3` cờ trên `sequence_05` phản ánh trung thực độ ổn định của bộ ngưỡng trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - **Trả lời:** Hai nguyên nhân có thể: **(1) ID swap** (hai xe bị tráo `track_id` giữa hai frame liền kề) hoặc **(2) Cuboid bị đặt lệch/nhảy vị trí (bad box)** ở một frame. **Một lượt mở ảnh để phân biệt:** mở hai frame liền kề tại điểm báo cờ — nếu thấy hai cụm xe thật hoán đổi `track_id` cho nhau là **ID swap**, còn nếu thấy hộp dịch sang chỗ trống không khớp điểm LiDAR là **bad box**.
