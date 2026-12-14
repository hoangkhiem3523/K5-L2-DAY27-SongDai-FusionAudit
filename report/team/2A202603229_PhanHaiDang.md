# Báo cáo cá nhân — PhanHaiDang-2A202603229

## 1. Thông tin thành viên

- Họ tên: Phan Hải Đăng
- MSSV: `2A202603229`
- Email: `dangphan151295@gmail.com`
- Bí danh & vai trò trong nhóm: `P3` — Trưởng nhật ký (`ket-qua/audit_log.csv`, giữ quỹ 30 lượt mở ảnh) và phụ trách CVAT `sequence_03`.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đóng góp giữ nguyên tiêu chí lô `calib_deg: 0.5` (~9 px ở `fx = fy = 1000 px`), siết `moving_speed_ms: 2.0` (do xe đỗ trong `track_health_01..04.csv` chỉ dao động ≤ `0.75 m/s` còn xe chạy ≥ `6.77 m/s`) và `v_max_car_ms: 40` (loại lỗi `implied_speed = 84 m/s` ở `sequence_03`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03` / frame `5, 6, 7` / `track_id = 10` (`speed = 12.88 m/s`) / `cam05` cho cờ `moving_only` (`9.7 px`). Kết luận **ĐÚNG (`SNS`)**: trên `cam05`, khung cuboid của xe chạy `track 10` bị trượt lệch sang trái khỏi thân xe đỏ ở cả 3 frame `5–7`, trong khi các xe đỗ (`track 1–6`) vẫn khớp khít với thân xe trên ảnh.
- Một lần đổi ý khi thấy số liệu mới: Ở `sequence_01` frame `0`, thoạt nhìn ô chiếu trực giao `Front` trong CVAT thấy có các chấm LiDAR rải phía sau nên nghi ngờ box bị lệch; sau khi kiểm tra lại trên ảnh camera `cam01/cam03/cam05` (`median_residual_px = 2.0–4.6 px`) và `Top/Side/Front` thấy cụm điểm chính vẫn nằm khít trong hộp, các chấm mờ kia là điểm của xe khác phía sau nên kết luận frame `0` sạch. Tương tự ở `sequence_03`, lúc đầu nhìn `track 2` ở frame `6–9` chưa thấy bất thường cho đến khi bật `Cuboid orientation` và đối chiếu ngược về frame `5` mới thấy rõ trục hướng đầu xe bị lật ngược `180°`.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu trên cùng một camera giữa **xe đỗ** và **xe chạy**:
  - **Calibration (`SNS`):** Cả xe đỗ lẫn xe chạy cùng lệch một khoảng tương đương nhau (ví dụ `sequence_01` `cam03`: xe đỗ lệch `15.8 px`, xe chạy lệch `13.3 px`).
  - **Đồng bộ thời gian (`SNS`/`PRC`):** Xe đỗ khớp (`2.1 px`), chỉ xe chạy bị lệch và độ lệch tăng theo vận tốc (ví dụ `sequence_03` `cam05`: xe chạy lệch `9.6 px`, chênh `+7.5 px` so với xe đỗ).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - Sở hữu và cập nhật `ket-qua/audit_log.csv` (commit `77071ad`): ghi nhận 7/30 lượt mở ảnh cho `sequence_01` (`P2`: frame 10 `track 4` `cam03`, frame 12 `track 3` `cam01`), `sequence_03` (`P3`: frame 5, 6, 7 `track 10` `cam05`) và `sequence_04` (`P4`: frame 0 `track 5` `cam01`, frame 6 `track 90` `cam01`), đảm bảo ≤ 3 lượt/track, ≤ 10 lượt/sequence và chừa quỹ cho `sequence_05`.
  - Dựng task CVAT 3D (`D27-SONGDAI-seq01`, `D27-SONGDAI-seq03`), xác nhận đủ 4/4 cờ trong `ket-qua/flags_03.csv` (`cam05` `moving_only` `SNS`; `track 2` `yaw_flip` `180°` `LBL`; `track 4` & `track 6` `implied_speed = 84 m/s` do ID swap `LBL` ở frame 11–12), và điền `TEAM.md` (commit `dde4a5a`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi **đồng bộ thời gian (sync offset)** giữa camera và LiDAR/nhãn (`SNS` hoặc `PRC` tùy lỗi cảm biến hay pipeline đóng dấu thời gian). Xe đỗ đứng yên nên lệch thời gian không làm đổi vị trí, còn xe chạy tiếp tục di chuyển trong khoảng lệch `Δt` nên cuboid bị trượt khỏi thân xe trên ảnh.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ tính khách quan cho tập kiểm tra độc lập (hold-out), tránh việc nhìn kết quả của `sequence_05` rồi chỉnh ngược lại ngưỡng cho "khớp" (overfitting / data leakage theo ngưỡng). Khóa bằng tag `lock-d27` giúp chứng minh bộ ngưỡng chọn từ `sequence_01..04` tổng quát hóa tốt trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể: (1) **ID swap** (hoán đổi `track_id` giữa 2 xe khác vị trí ở 2 frame liên tiếp, như `track 4` và `track 6` ở `sequence_03` frame 11–12), hoặc (2) **lỗi tọa độ/nhảy box (ghost/outlier jump)** khi một cuboid bị gán sai vị trí ở 1 frame rồi quay lại hoặc biến mất. Một lượt mở ở frame chuyển tiếp (`f` hoặc `f+1` trên camera thấy rõ xe đó): nếu thấy `track_id` của 2 xe tráo cho nhau trong khi thân xe trên ảnh/LiDAR đứng yên thì là **ID swap**; nếu chỉ có 1 box nhảy vọt ra chỗ trống không có xe thật thì là **nhảy tọa độ / ghost**.
