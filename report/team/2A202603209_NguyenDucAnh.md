# Báo cáo cá nhân — NguyenDucAnh-2A202603209

## 1. Thông tin thành viên

- Họ tên: (Đức Anh tự điền và commit)
- MSSV: 2A202603209
- Email: (Đức Anh tự điền và commit)
- Bí danh & vai trò trong nhóm: **P5 — Điều phối & Báo cáo / Slide** (giữ nhịp 180 phút, 2 mốc cứng phút 80 & 135, tổng hợp `report/team/group_report.md` và 5 slide `ket-qua/present.pdf`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Theo dõi thống kê trên 4 sequence để tổng hợp bảng ngưỡng vào slide 1: giữ cứng tiêu chí lô `calib_deg: 0.5` (~9 px), phân tách rõ cụm xe đỗ (`≤ 0.75 m/s`) và xe chạy (`≥ 6.77 m/s`) bằng `moving_speed_ms: 2.0`, và `size_cv: 0.05` để loại nhiễu nhỏ `0.021` trên `seq03` nhưng vẫn bắt `seq01 track 3` (`0.1111`).
- **Một cờ đã xem / rà soát cùng nhóm (seq / frame / track / camera, đúng hay sai, vì sao):** Rà soát kết quả soi `sequence_03`, frame `5–7`, `track 10`, `cam05` (`moving_only`, chênh lệch xe chạy − xe đỗ = `9.7 px`) → **ĐÚNG (`SNS`/`PRC`)**, vì xe đỗ vẫn khớp sát ảnh (`2.1 px`), chỉ xe đang chạy bị trượt khỏi thân xe (`9.6 px`), đối lập rõ với lỗi calibration ở `sequence_01 cam03` (`15.8 px` trên xe đỗ và `13.3 px` trên xe chạy).
- **Một lần đổi ý khi thấy số liệu mới:** Ban đầu dự định ghi quyết định "Hold cả sequence" cho `sequence_01` và `sequence_05` khi thấy cờ calibration; sau khi đối chiếu bảng độ lệch từng camera thấy `cam01`/`cam05` ở `seq01` (`2.0–2.4 px`) và `cam03`/`cam05` ở `seq05` (`2.1–2.6 px`) hoàn toàn sạch, nhóm chuyển sang quyết định ở **đơn vị nhỏ nhất đúng** (chỉ Rework đúng camera từ frame lỗi và đúng track lỗi, Release các camera sạch).
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So độ lệch trung vị giữa hai nhóm vận tốc trên cùng camera: **cả xe đỗ lẫn xe chạy lệch như nhau** từ một frame *k* trở đi là **calibration (`SNS`)**; **xe đỗ khớp, chỉ xe chạy lệch** tăng theo vận tốc là **đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- Hoàn thiện báo cáo tổng hợp nhóm [report/team/group_report.md](group_report.md).
- Thiết kế và xuất 5 slide trình bày [ket-qua/present.pdf](../../ket-qua/present.pdf) (không dán ảnh dữ liệu, mọi kết luận đều gắn con số từ `thresholds.yaml`, `check_report.md`, `flags_holdout.csv`, `qc6.csv`).
- Điều phối tiến độ đạt đúng mốc khóa tag `lock-d27` (commit `77071ad`) và kiểm mốc nộp cuối `submit`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - **Trả lời:** Nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa ảnh camera và dữ liệu LiDAR/cuboid. Xe đứng yên không thay đổi vị trí theo thời gian nên vẫn khớp khung chiếu, còn xe đang chạy đã dịch chuyển trong khoảng lệch thời gian $\Delta t$ khiến khung hộp trượt 10 px khỏi thân xe. Mã nguyên nhân gốc: **`SNS`** (đồng bộ cảm biến) hoặc **`PRC`** (quy trình ghép timestamp dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - **Trả lời:** Vì `sequence_05` là tập kiểm tra độc lập (hold-out) dùng để đo xem bộ ngưỡng có tổng quát hóa tốt sang dữ liệu mới hay không. Nếu chỉnh ngưỡng sau khi đã xem `sequence_05` sẽ gây rò rỉ dữ liệu (overfit vào hold-out), làm sai lệch đánh giá năng lực thật của bộ kiểm tra.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - **Trả lời:** Hai nguyên nhân có thể là **(1) Hoán đổi ID (ID swap)** giữa hai xe khác nhau ở hai frame liên tiếp (như `track 3` và `track 8` ở `seq05` frame 14→15), hoặc **(2) Lỗi đặt hộp nhảy vị trí (bad box)** ở một frame. **Một lượt mở ảnh để phân biệt:** xem hai frame liên tiếp tại điểm cờ — nếu hai xe thật đổi `track_id` cho nhau là **ID swap**, còn nếu hộp nhảy ra vị trí không có cụm điểm LiDAR/xe thật là **bad box**.
