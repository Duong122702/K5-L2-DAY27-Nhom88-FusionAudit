# Báo cáo cá nhân — CaoVanDuong-2A202604056

## 1. Thông tin thành viên

- Họ tên: Cao Văn Dương
- MSSV: 2A202604056
- Email: duong.cv.hec@gmail.com
- Bí danh & vai trò trong nhóm: P5 · Điều phối (Lead). Chủ sequence 01 (≤ 6 lượt mở ảnh), làm T1, `TEAM.md`, gắn tag `lock-d27`, viết `group_report.md` và nộp cuối.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đồng ý giữ `calib_deg: 0.5`. Cờ `calib_step` seq 01 cam03 đo được 1,10°, trong `calib_log.json` góc quay cam03 đổi 0,9° từ frame 8, gấp gần 2 lần tiêu chí 0,5° (≈ 9 px với fx 1000). Ảnh cam03 frame 8 lệch khoảng 10–15 px, cờ đúng (1/1). Đồng ý `calib_min_frames: 3` vì bậc kéo dài 12 frame (8–19), vượt xa 3. Đồng ý `size_cv: 0.05`: 38/41 track có size_cv = 0, cao nhất tiếp theo chỉ 0,021 (03/T4, 03/T6), còn 01/T3 là 0,111. Ngưỡng 0,05 tách 01/T3 khỏi phần còn lại, và cờ này đúng trên ảnh (1/1).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq 01 / frame 8 / T2 (xe đỗ) và T10 (xe chạy 13,4 m/s) / cam03, cờ `calib_step` ĐÚNG. Ở frame 7, hộp T2 còn ôm khít (< 5 px). Sang frame 8, hộp T2 lệch khoảng 10–15 px, và T10 trong cùng ảnh lệch cỡ bằng T2. Lệch nhảy bậc từ một frame và không phụ thuộc tốc độ, nên đây là calibration (SNS). Cờ thứ hai: seq 01 / frame 9→10 / T3 / cam01, cờ `size_drift` ĐÚNG. Hộp ôm vừa xe ở frame 9, sang frame 10 thì dài thừa khoảng 1 m (l 4,35 → 5,44 m), trong khi xe đứng yên và w, h không đổi, nên đây là lỗi nhãn LBL. Precision seq 01: 2/2.
- Một lần đổi ý khi thấy số liệu mới: lúc đầu nghe "cam03 lệch" tôi nghi lỗi đồng bộ, vì seq 03 của nhóm vừa có ca đồng bộ ở cam05. Khi mở ảnh, frame 7 còn khít, sang frame 8 xe chạy T10 lại lệch cỡ bằng xe đỗ T2 (cả hai khoảng 10–15 px), chứ không lệch hơn hẳn như kiểu đồng bộ (seq 03: xe chạy 80 px, xe đỗ 2 px). `calib_log.json` cũng cho thấy góc cam03 nhảy 0,9° đúng ở frame 8, rồi giữ nguyên tới frame 19. Vì vậy tôi đổi kết luận sang calibration (SNS) và ghi `calib_step_frame = 8` cho cam03 trong qc6.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trong cùng một ảnh, và so frame trước với frame sau bậc. Calibration sai thì xe đỗ cũng lệch, và lệch bằng xe chạy, nhảy bậc từ một frame rồi giữ nguyên. Ở seq 01 cam03, frame 7 khít, frame 8 có T2 (đỗ) và T10 (chạy) cùng lệch khoảng 10–15 px. Đồng bộ sai thì xe đỗ vẫn khớp, chỉ xe chạy lệch.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `flags_01.csv` dòng 2–3 (checked = yes, correct = yes).
  - `goi_seq01.md`: 6 dòng audit_log seq 01 reviewer P5 (T2 f7, T2 f8, T10 f8, T7 f8, T3 f9, T3 f10), bảng check_report seq 01 (calib_step 1/1, size_drift 1/1), 3 dòng qc6 seq 01 (cam01 LBL Rework, cam03 SNS Rework từ frame 8, cam05 LBL Rework) và 2 dòng decision (cam03 từ frame 8, T3 frame 10–19). Trần Anh và Huy gộp các phần này vào `audit_log.csv`, `check_report.md`, `qc6.csv`, `decision.md`.
- `TEAM.md`: thông tin nhóm, bảng thành viên, mục T1 (frame 0 seq 01: xe đỗ T1 và xe chạy T7 đều khớp ba nhân chứng).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng lỗi ở **đồng bộ thời gian** giữa camera và LiDAR, mã **SNS** (hoặc **PRC** nếu lỗi do bước xử lý gán timestamp). Nếu là calibration thì phép chiếu sai với mọi điểm, xe đỗ cũng phải lệch. Ở đây xe đỗ khớp, chứng tỏ calibration ổn. Xe chạy lệch vì ảnh và point cloud chụp cách nhau Δt, trong thời gian đó xe đi thêm v·Δt. Lấy ví dụ xe chạy 10 m/s cách camera 20 m: lệch 10 px ≈ 0,2 m, ứng với Δt ≈ 20 ms. Để chắc chắn, cần xem thêm một xe chạy nhanh hơn: nó phải lệch nhiều hơn. Ngược lại, seq 01 của tôi là ca calibration: xe đỗ T2 và xe chạy T10 cùng lệch khoảng 10–15 px trên cam03.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Seq 05 là dữ liệu hold-out, dùng để ước lượng ngưỡng hoạt động thế nào trên một lô mới chưa từng thấy. Nếu xem cờ seq 05 rồi mới sửa ngưỡng, ngưỡng sẽ bị chỉnh theo chính dữ liệu dùng để chấm. Khi đó precision trên seq 05 đẹp giả và không còn nói lên điều gì về lô thật. Tag `lock-d27` gắn vào commit chứa `thresholds.yaml` trước khi chạy seq 05, nên coach kiểm được rằng ngưỡng không đổi sau khi nhìn thấy hold-out. Vì thế seq 05 chỉ được chạy đúng một lần, với ngưỡng đã khóa.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) **Đổi ID**: hai xe gần nhau bị tráo `track_id` giữa frame k và k+1, nên vị trí của một ID nhảy sang xe kia. Dấu hiệu là thường có cả hai track cùng bị cờ ở cùng frame, như seq 03 T4/T6 với 84 m/s. (2) **Box một frame bị đặt sai chỗ** (kéo nhầm hoặc gõ sai tọa độ), trong khi xe thật không nhảy. Một lượt mở ảnh: mở frame k+1 (ngay sau bước nhảy) trên camera thấy xe, rồi xem hộp mang ID đó. Nếu nó ôm một xe khác (khác màu, khác dáng so với frame k) thì là đổi ID, mã LBL, cần đổi lại ID. Nếu hộp nằm trên mặt đường trống còn xe cũ vẫn ở chỗ cũ thì là box đặt sai, mã LBL, cần sửa vị trí.

> Ghi chú dùng AI (chỉ trên số liệu và mã nguồn, không đưa ảnh vào): Claude Code hỗ trợ tính độ lệch px dự đoán từ `calib_log.json`, tính tốc độ và kích thước track từ `labels.json`, và soạn văn bản báo cáo. Cách kiểm lại: số liệu đối chiếu với `ket-qua/track_health_01.csv`, `flags_01.csv`, `thresholds.yaml`. Sáu lượt xem ảnh seq 01 do tôi tự mở trên CVAT và xác nhận.
