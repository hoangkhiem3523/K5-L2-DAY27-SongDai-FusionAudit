# Báo cáo cá nhân — HoangBaDat-2A202603100

## 1. Thông tin thành viên

- Họ tên: Hoàng Bá Đạt
- MSSV: 2A202603100
- Email: hdat2031@gmail.com
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (phụ trách máy CVAT `sequence_04`, lập `ket-qua/qc6.csv`, `ket-qua/decision.md` và soát số liệu toàn bài)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Tham gia rà soát phân bố `track_health_04.csv` và thống nhất các ngưỡng trong `ket-qua/thresholds.yaml`, đặc biệt `no_support_frames: 3` (bắt box ma `seq04 track 90` xuất hiện 8 frame với `< 10` điểm LiDAR và `median_residual_px` trống) và `car_size_range.l: [3.0, 6.0]` (bắt `seq04 track 5` có `l_mean = 9.50 m` vượt xa mức xe con ~4,5 m).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):
  - `sequence_04 / frame 0 / track 5 / cam01` (luật `size_plausible`): **Đúng (`correct=yes`)** — hộp dài `9.50 m` vượt xa cụm điểm LiDAR xe con (~4,5 m ở giữa), hai đầu hộp rỗng không có điểm LiDAR (lỗi `LBL`).
  - `sequence_04 / frame 6 / track 90 / cam01` (luật `no_support`): **Đúng (`correct=yes`)** — box ma (ghost) tồn tại frame `4..11`, không có điểm LiDAR (`< 10 pts`) và không có xe thật trên ảnh (lỗi `MDL` / `LBL`).
- Một lần đổi ý khi thấy số liệu mới: Khi thấy `track 5` trên `track_health_04.csv` có `median_residual_px = 8.5 px` (cao hơn các track khác `1.5–4.4 px`), ban đầu nghi có thể là lỗi calibration/đồng bộ cục bộ; nhưng khi đối chiếu toàn bộ các xe đỗ và xe chạy khác trong `sequence_04` (đều `1.5–4.4 px`) và mở CVAT thấy hộp `track 5` bị vẽ quá dài `9.50 m` (2 đầu rỗng), đã đổi kết luận sang lỗi nhãn cuboid (`LBL`), không phải lỗi cảm biến (`SNS`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu (px trung vị) giữa **xe đỗ** và **xe chạy** trên cùng camera. Nếu xe đỗ và xe chạy lệch **như nhau** (và thường nhảy bậc từ một frame rồi giữ nguyên) thì là lệch **calibration**; nếu xe đỗ **khớp** còn xe chạy lệch mạnh và tăng theo vận tốc thì là lệch **đồng bộ thời gian**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`):
  - Dựng task CVAT 3D `D27-SongDai-seq04` cho `data/sequence_04` và soi xác nhận cờ trên `sequence_04`.
  - Lập đầy đủ 15 dòng (5 sequence × 3 camera) trong `ket-qua/qc6.csv` và viết quyết định chi tiết kèm `condition` trong `ket-qua/decision.md`.
  - Soát chéo số liệu của toàn bộ báo cáo và slide trước khi nộp.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng do **lệch đồng bộ thời gian** giữa camera và LiDAR (ảnh và nhãn cuboid không chụp cùng một thời điểm nên xe đứng yên vẫn khớp còn xe đang di chuyển bị trượt khỏi hộp). Mã nguyên nhân gốc: **`SNS`** (cảm biến/đồng bộ) hoặc **`PRC`** (quy trình đồng bộ/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh **rò rỉ dữ liệu / quá khớp (overfitting)** vào tập kiểm tra (`sequence_05`). Khóa ngưỡng bằng tag `lock-d27` trước khi xem `sequence_05` giúp đánh giá trung thực khả năng tổng quát hóa của bộ ngưỡng và bộ luật trên dữ liệu mới chưa từng thấy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - Hai nguyên nhân có thể: (1) **Nhầm ID (ID swap)** — cùng một `track_id` bị nhảy từ xe này sang xe khác ở vị trí cách xa nhau giữa 2 frame liên tiếp; hoặc (2) **Box ma / đặt sai vị trí cuboid** (nhãn bị nhảy vọt bất thường hoặc gán nhầm ở một frame đơn lẻ).
     - Một lượt mở ảnh để phân biệt: Mở đúng cặp frame xảy ra bước nhảy tốc độ của `track_id` đó trên CVAT (xem góc nhìn 3D + ảnh camera): nếu thấy `track_id` gắn lên **hai chiếc xe khác nhau** ở 2 frame liên tiếp thì là **ID swap**; nếu vẫn là vùng trống không có xe / hộp bị kéo vọt khỏi điểm LiDAR của cùng một xe thì là **lỗi đặt vị trí cuboid / box ma**.
