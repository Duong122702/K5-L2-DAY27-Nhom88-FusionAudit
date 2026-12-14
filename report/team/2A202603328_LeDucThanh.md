# Báo cáo cá nhân — LeDucThanh-2A202603328

## 1. Thông tin thành viên

- Họ tên: Lê Đức Thanh
- MSSV: 2A202603328
- Email: 232163895+leducthanh26012003@users.noreply.github.com
- Bí danh & vai trò trong nhóm: P1 · Trưởng guideline (chốt ngưỡng, sinh cờ, lập kế hoạch xem), chủ sequence 05 (hold-out)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: 6 ngưỡng trong `ket-qua/thresholds.yaml`, đặt ở khoảng trống của phân bố 41 track (sequence 01–04), `calib_deg` giữ 0,5. Ví dụ: `moving_speed_ms: 3.0` vì 25 track ≤ 0,75 m/s và 16 track ≥ 6,77 m/s; `v_max_car_ms: 30` vì tốc độ giữa hai frame lớn nhất 14,1 m/s rồi nhảy lên 84,5 m/s; `size_cv: 0.05` tách 01/T3 (0,111) khỏi 03/T4, 03/T6 (0,021). Bộ ngưỡng sinh 8 cờ ở sequence 01–04 (seq 02 không có cờ) và 3 cờ ở seq 05; cả nhóm xác nhận 11/11 cờ đúng (8/8 ở seq 01–04, 3/3 ở seq 05). Đối chiếu chi tiết ở mục 5.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq 05 · frame 14 · cam01 · `calib_step` 0,75°. Xe đỗ T4 (0,6 m/s) có hộp chiếu dời sang trái so với thân xe khoảng 15 px, gần như không lệch theo chiều dọc (≤ 2 px), nên phần đuôi phải của xe lòi ra ngoài hộp; xe chạy T9 (11,2 m/s) trong cùng ảnh cũng dời sang trái khoảng 14 px. Ở frame 11 cả hai chỉ lệch 1–3 px. Lệch cùng hướng, cùng cỡ giữa xe đỗ và xe chạy, xuất hiện từ một frame rồi giữ nguyên, nên là lỗi calibration: cờ **đúng**, mã `SNS`. `calib_log.json` xác nhận góc cam01 đổi 0,7° từ frame 12, cam03 và cam05 không đổi.
- Một lần đổi ý khi thấy số liệu mới: lần xem đầu tôi ghi T9 "không lệch", tức xe đỗ lệch còn xe chạy khớp, không giống mẫu calibration lẫn mẫu đồng bộ. Đối chiếu với độ lệch do script tính (T9 lệch 14 px trên cam01 frame 14, chỉ 0–1 px trên cam03 và cam05), tôi nhận ra mình đã xem T9 không đúng camera. Xem lại T9 trên cam01 thì T9 lệch như T4, nên tôi đổi kết luận sang calibration.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: xe đỗ. Xe đỗ lệch (và lệch bằng xe chạy) là calibration; xe đỗ khớp mà chỉ xe chạy lệch, lệch tăng theo tốc độ là đồng bộ. Seq 05 cam01: xe đỗ trung vị 13,5 px, xe chạy 11,4–12,5 px → calibration. Seq 03 cam05: xe đỗ T5 2 px, xe chạy T10 80 px → đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`): `thresholds.yaml`, `track_health_01..04.csv`, `flags_01..04.csv` (commit `ca2f245`, trước tag `lock-d27`); `flags_holdout.csv` và `goi_seq05.md` (commit `196a2c3`); 4 dòng `sequence_05` với `reviewer` P1 trong `audit_log.csv`, 3 dòng `sequence_05` trong `qc6.csv` và 2 dòng `sequence_05` trong `decision.md` (lấy từ `goi_seq05.md`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian giữa camera và LiDAR, không phải calibration. Nếu camera bị xoay thì mọi hộp đều dời, kể cả xe đỗ. Ở đây xe đỗ khớp, chỉ xe chạy lệch, vì ảnh và point cloud chụp lệch nhau một khoảng thời gian nên xe càng nhanh càng lệch. Mã `SNS` (hoặc `PRC` nếu lỗi do bước xử lý timestamp). Ví dụ trong lab: seq 03 cam05, xe đỗ T5 lệch 2 px, xe chạy T10 lệch 80 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là dữ liệu hold-out để đo ngưỡng có dùng được trên dữ liệu chưa thấy hay không. Nếu chỉnh ngưỡng sau khi xem kết quả seq 05 thì ngưỡng bị khớp theo chính dữ liệu đó, precision trên seq 05 không còn nói lên điều gì. Nhóm khóa ngưỡng ở tag `lock-d27` rồi mới chạy seq 05 đúng một lần: 3 cờ, 3/3 đúng.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) Đổi ID: hai track tráo xe cho nhau, nên tâm track nhảy sang vị trí xe kia. (2) Hộp sai vị trí ở một frame (vẽ nhầm chỗ hoặc gán nhầm vào vật khác) rồi frame sau trở lại. Một lượt mở ảnh: xem frame ngay sau bước nhảy trên camera thấy rõ xe. Nếu hộp của track đó nằm trên một xe khác và có track khác nhảy ngược lại đúng xe cũ thì là đổi ID; nếu chỉ track đó nhảy và frame sau quay về xe cũ thì là hộp sai một frame. Ở seq 05, T3 (95 m/s) và T8 (91 m/s) cùng nhảy giữa frame 14 và 15 và tráo xe cho nhau đến frame 19, nên là đổi ID.

## 5. Dùng AI và cách kiểm lại gợi ý ngưỡng

Claude Code trên máy chạy `python -m labkit --health` cho sequence 01–04, tóm tắt phân bố 41 track, đề xuất ngưỡng, sinh cờ và tính độ lệch hình chiếu theo track và frame. Chỉ đưa số liệu (các tệp `track_health_0N.csv`, `labels.json`, `calib_log.json`), không đưa ảnh. Việc xem ảnh trên CVAT và kết luận đúng/sai cho từng cờ do tôi làm. Tôi in 4 tệp `track_health_0N.csv` và đối chiếu từng con số ghi trong `# lý do:`:

| Ngưỡng | Con số trong lý do | Đối chiếu với CSV | Kết quả |
| --- | --- | --- | --- |
| `calib_min_frames: 3`, `no_support_frames: 3` | 40/41 track dài 20 frame, ngắn nhất 8 frame | Cột `frames`: mọi track 20, riêng 04/T90 = 8 | Khớp |
| `moving_px: 6.0` | Xe chạy 1,5–6,6 px; xe đỗ 1,4–8,5 px; trung vị hai nhóm chênh ≤ 1 px mỗi sequence; 6 px ≈ 0,34° | Cột `median_residual_px` tách theo `speed_ms`. Chênh trung vị chạy − đỗ: 01 0,1 px · 02 0,5 · 03 0,85 · 04 0,5. 04/T90 trống residual nên bỏ ra. `calib_log.json`: fx = 1000 ở cả 3 camera, atan(6/1000) = 0,34° | Khớp |
| `moving_speed_ms: 3.0` | 25 track ≤ 0,75 m/s, 16 track ≥ 6,77 m/s | Cột `speed_ms`: mỗi sequence 4 track chạy (T7–T10); lớn nhất nhóm đỗ 0,75 (04/T3), nhỏ nhất nhóm chạy 6,77 (01/T9) | Khớp |
| `size_cv: 0.05` | 38 track = 0; 0,021 ở 03/T4, 03/T6; 0,111 ở 01/T3 | Cột `size_cv`: 03/T4 = 0,0208, 03/T6 = 0,021, 01/T3 = 0,1111, còn lại 0 | Khớp |
| `yaw_jump_deg: 120` | 40 track = 0, một track 180 | Cột `max_yaw_jump_deg`: chỉ 03/T2 = 180 | Khớp |
| `v_max_car_ms: 30` | `speed_ms` lớn nhất 13,4 (01/T10); tốc độ giữa hai frame p99 13,6, lớn nhất 14,1, rồi nhảy lên 84,5 (03/T4, 03/T6 frame 12) | `speed_ms` 01/T10 = 13,36 khớp. Tốc độ giữa hai frame không có trong `track_health`, được tính từ `labels.json` (767 cặp frame) | Khớp với CSV; phần tốc độ giữa hai frame lấy từ `labels.json` |
| `car_size_range` | `l_mean` 4,21–4,90 m, một track 9,5 m | Cột `l_mean`: nhỏ nhất 4,21 (02/T4), lớn nhất 4,9 (01/T3), riêng 04/T5 = 9,5 | Khớp |

Kiểm thêm theo từng frame, vì luật `calib_step` và `moving_only` xét từng camera × frame chứ không xét trung vị cả track: chạy lại đúng phép tính của hai luật với ngưỡng đã khóa. Seq 02 (không có cờ) có góc lệch lớn nhất 0,24° (< 0,5°) và chênh xe chạy − xe đỗ lớn nhất 4,5 px (< 6 px), trong khi seq 01 có 12 frame vượt 0,5° (đến 1,16°) và seq 03 có 10 frame chênh quá 6 px (đến 13,8 px). Như vậy seq 02 sạch không phải do ngưỡng quá lỏng. `moving_px` là ngưỡng sát nhất (4,5/6 px ở seq 02).

Hai điểm tôi còn lưu ý: `moving_speed_ms` (3,0) và `v_max_car_ms` (30) khác giá trị mẫu (1,0 và 50) vì tôi đặt vào giữa khoảng trống của phân bố; số px trong mục 2 lấy từ độ lệch script tính, phần mắt thấy là hướng lệch và việc xe đỗ, xe chạy lệch như nhau.
