# Báo cáo cá nhân — HoangSyKhiem-2A202603244

## 1. Thông tin thành viên

- Họ tên: Hoàng Sỹ Khiêm
- MSSV: 2A202603244
- Email: hoangsikhiem3523@gmail.com
- Bí danh & vai trò trong nhóm: **P2 — Người chạy lệnh & Quản lý Repo** (`labkit`, `fusion_checks_l2.py`, `flags_*.csv`, tag `lock-d27`, chạy hold-out `sequence_05`, CVAT `sequence_01` & `sequence_05`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Phối hợp cùng P1 rà soát 4 bảng `track_health_01..04.csv` (41 track). Ủng hộ siết `moving_speed_ms: 2.0` (xe đỗ ≤ `0.75 m/s`, xe chạy ≥ `6.77 m/s`, khoảng trống rõ ràng) và `v_max_car_ms: 40` (tốc độ tối đa hợp lệ là `13.36 m/s`, đặt 40 m/s tránh báo nhầm xe chạy nhanh nhưng bắt chắc ID swap 84–95 m/s), giữ nguyên tiêu chí lô `calib_deg: 0.5`.
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):**
  - `sequence_01`, frame `10`, `track 4` (xe đỗ) & `track 7` (xe chạy), `cam03`: cờ `calib_step` (`1.10 deg`, frame 8–19) → **ĐÚNG (`SNS`)**, vì trên ảnh 2D `cam03` khung hộp chiếu của cả xe đỗ lẫn xe chạy đều trượt khỏi thân xe ~`19–29 px`, trong khi ở frame `0` chỉ lệch `1–3 px`.
  - `sequence_01`, frame `12`, `track 3`, `cam01`/3D: cờ `size_drift` (`+25%`, frame 10–19) → **ĐÚNG (`LBL`)**, hộp cuboid thừa đầu/đuôi ~50 cm so với cụm điểm LiDAR.
  - `sequence_05`, frame `14–15`, `cam01`: xác nhận cả 3/3 cờ hold-out (`calib_step` `0.75 deg` trên `cam01` frame 12–19 → `SNS`; `implied_speed` `95/91 m/s` do ID swap giữa `track 3` và `track 8` từ frame 14→15 → `LBL`).
- **Một lần đổi ý khi thấy số liệu mới:** Ban đầu khi mở `sequence_01` frame 10 chỉ nhìn khung 3D Point Cloud thấy giống hệt frame 0 nên suýt nghĩ cờ `calib_step` bị báo nhầm; sau khi đối chiếu số liệu `residuals` trên `cam03` (nhảy từ `1–3 px` lên `15.8–28.8 px` ở cả xe đỗ và xe chạy) và nâng cấp CVAT lên `v2.85.0` để xem hình chiếu 2D mới thấy rõ góc camera `cam03` bị xoay lệch hẳn.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So độ lệch trung vị (`px`) của **xe đỗ** và **xe chạy** trên cùng một camera: lệch calibration làm **cả xe đỗ lẫn xe chạy lệch như nhau** (vd `seq01 cam03`: đỗ `15.8 px`, chạy `13.3 px`); lệch đồng bộ thì **xe đỗ khớp, chỉ xe chạy lệch** theo vận tốc (vd `seq03 cam05`: đỗ `2.1 px`, chạy `9.6 px`).

## 3. Bằng chứng

- Tạo và quản lý repo công khai `K5-L2-DAY27-SongDai-FusionAudit`, nâng cấp CVAT local lên `v2.85.0`, dựng task CVAT `seq01` & `seq05`.
- Xuất `ket-qua/track_health_01..04.csv`, chạy `fusion_checks_l2.py` tạo và cập nhật `ket-qua/flags_01..04.csv`, viết hỗ trợ `ket-qua/check_report.md`, gắn tag `lock-d27` tại commit `77071ad`, chạy hold-out 1 lần ra `ket-qua/flags_holdout.csv` (commit `571e148`), và hỗ trợ tổng hợp `report/team/group_report.md` + `ket-qua/present.pdf`.
- Đóng góp 4 lượt mở ảnh xác nhận có căn cứ trong `ket-qua/audit_log.csv` (`seq01` 2 lượt, `seq05` 2 lượt).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - **Trả lời:** Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn. Vì xe đỗ không di chuyển nên dù lệch timestamp vẫn khớp ảnh, còn xe đang chạy đã đi thêm một đoạn trong khoảng trễ $\Delta t$ nên hình chiếu hộp trượt khỏi thân xe. Mã nguyên nhân gốc là **`SNS`** (cảm biến/đồng hồ đồng bộ) hoặc **`PRC`** (quy trình ghép timestamp dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - **Trả lời:** Để đảm bảo `sequence_05` đóng vai trò **tập kiểm tra độc lập (hold-out)**, đánh giá khách quan khả năng tổng quát hóa của bộ ngưỡng và bộ kiểm tra trên dữ liệu chưa từng thấy. Nếu xem kết quả `sequence_05` rồi mới chỉnh ngưỡng thì sẽ bị rò rỉ dữ liệu (data leakage / overfitting ngưỡng), khiến kết quả chấm hold-out không còn phản ánh chất lượng thật khi đưa vào vận hành.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - **Trả lời:** Hai nguyên nhân có thể là: **(1) Hoán đổi ID (ID swap)** giữa hai xe khác nhau ở hai frame liền kề (box của cả hai xe đều ôm đúng cụm điểm LiDAR, chỉ bị tráo `track_id`), hoặc **(2) Cuboid bị đặt sai vị trí / nhảy cóc (bad box)** ở một frame (hộp bị đặt lệch sang chỗ trống không khớp xe). **Một lượt mở ảnh để phân biệt:** mở đúng 2 frame liền kề tại thời điểm cờ (vd frame `k` và `k+1`) trên 3D/camera — nếu thấy `track_id` của hai xe thật đổi vị trí cho nhau là **ID swap**, còn nếu thấy hộp nhảy ra vị trí không có xe/cụm LiDAR là **bad box**.
