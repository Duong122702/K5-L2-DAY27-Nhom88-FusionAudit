# Báo cáo cá nhân — NguyenVietMinh-2A202604043

## 1. Thông tin thành viên

- Họ tên: Nguyễn Việt Minh
- MSSV: 2A202604043
- Email: ghi trong `TEAM.md` (dòng P2)
- Bí danh & vai trò trong nhóm: P2 · Người chạy lệnh — chủ sequence 04 (≤ 6 lượt mở ảnh) và làm 5 slide `ket-qua/present.pdf`

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đồng ý giữ `car_size_range` l = 3,0–6,0 m của Thanh — l_mean 40/41 track nằm trong 4,21–4,90 m, chỉ 04/T5 = 9,50 m vượt; ngưỡng này bắt đúng T5 (đã xác nhận trên ảnh, precision 1/1). Đồng ý `no_support_frames: 3` — 04/T90 có 0 điểm LiDAR ở 8/8 frame, vượt xa 3 frame liền; cờ đúng 1/1.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq 04 / frame 8 / T5 / cam01 — cờ `size_plausible` ĐÚNG: box dài 9,50 m (9 xe khác 4,25–4,79 m) nhưng trên ảnh là xe con, hộp thừa hai đầu ra mặt đường; điểm LiDAR trong box chỉ trải 4,77 m → LBL, vẽ lại l ≈ 4,8 m. Lượt thứ hai: seq 04 / frame 7 / T90 / cam01 — cờ `no_support` ĐÚNG: 0 điểm LiDAR ở 8/8 frame, ảnh là đường trống → box ma (LBL/MDL), xóa track. Precision seq 04: 2/2.
- Một lần đổi ý khi thấy số liệu mới: lúc chỉ có số LiDAR (T5: điểm trong box chỉ trải 4,77 m trên box 9,50 m; T90: 0 điểm kể cả nới box 1 m) mình để seq 04 ở **Hold** vì Rework cần lỗi đã xác nhận bằng lượt mở ảnh; sau khi mở ảnh cam01 (f8: xe con thừa hai đầu; f7: đường trống) mình đổi sang **Rework LBL** cho T5 và T90.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so **xe đỗ với xe chạy trong cùng một ảnh**. Calibration sai → xe đỗ và xe chạy lệch bằng nhau, lệch nhảy bậc từ một frame rồi giữ nguyên; đồng bộ sai → xe đỗ khớp, chỉ xe chạy lệch và chạy càng nhanh càng lệch. Số của nhóm: seq 03 cam05 xe đỗ trung vị 2,1 px, xe chạy 9,6 px (frame 2: T5 đỗ 2 px, T10 chạy 80 px) → đồng bộ; seq 04 xe đỗ 1,7–4,1 px, xe chạy 1,5–4,4 px → không có dấu hiệu nào.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `flags_04.csv` dòng 2–3 (checked = yes, correct = yes); `audit_log.csv` 2 dòng seq 04 reviewer P2 (T5 f8, T90 f7); `check_report.md` dòng size_plausible 04 và no_support 04 (1/1); `goi_seq04.md` (3 dòng qc6 seq 04 Rework LBL + 2 dòng decision T5, T90 gửi Huy gộp vào `qc6.csv`, `decision.md`); `present.pdf` (5 slide)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian** giữa camera và LiDAR, không phải calibration. Nếu calibration sai thì mọi hộp dời như nhau, xe đỗ cũng phải lệch; ở đây xe đỗ khớp, chỉ xe chạy lệch, và độ lệch tăng theo vận tốc (ảnh chụp lệch Δt so với nhãn nên xe chạy đã đi thêm v·Δt). Mã nguyên nhân **SNS** (đồng bộ chấp nhận cả `PRC` nếu lỗi do bước xử lý gán timestamp). Số của nhóm minh họa đúng dấu hiệu này: seq 03 cam05 frame 2 xe đỗ T5 lệch 2 px, xe chạy T10 lệch 80 px; cam01 và cam03 hai nhóm chênh dưới 1 px → chỉ cam05 lệch đồng bộ. Quyết định ở đơn vị nhỏ nhất: Rework cam05, không phải cả sequence.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là **hold-out**: nó đo xem ngưỡng đặt từ sequence 01–04 (41 track) có dùng được cho lô mới hay không. Nếu chỉnh ngưỡng sau khi đã thấy cờ của seq 05 thì ngưỡng bị "học" theo chính dữ liệu kiểm tra, precision trên seq 05 sẽ đẹp giả và không còn ước lượng đúng hiệu năng trên lô thật. Tag `lock-d27` ghi lại commit ngưỡng trước khi chạy seq 05 (chạy đúng một lần) để coach chấm ngưỡng và hold-out tại đúng commit đó; ngưỡng sửa sau tag không được tính.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (1) **đổi ID** — hai xe gần nhau tráo `track_id` giữa hai frame, nên vị trí của ID nhảy sang xe kia (seq 03: T4 nhảy x 23,0 → 31,5 m giữa frame 11 và 12 = 84 m/s, T6 nhảy ngược lại; cả hai track cùng cờ ở cùng chỗ là dấu hiệu đổi ID); (2) **box của một frame đặt sai vị trí** (gõ sai toạ độ / kéo nhầm box) hoặc timestamp frame sai làm Δt quá nhỏ — xe vẫn ở chỗ cũ nhưng nhãn nhảy. Một lượt mở ảnh: mở track đó ở **frame k+1** (frame ngay sau bước nhảy) trên camera nhìn thấy xe, so với frame k: nếu hộp mang ID đó giờ ôm **một xe khác** (khác màu/dáng) thì là đổi ID (LBL, đổi lại ID); nếu hộp nằm trên **mặt đường trống** còn chiếc xe cũ vẫn ở vị trí cũ thì là box đặt sai (LBL, sửa vị trí); nếu hộp vẫn ôm đúng xe thì nghi timestamp (PRC).

> Ghi chú dùng AI (coach cho phép, chỉ trên số liệu và mã nguồn, không đưa ảnh vào): Claude Code hỗ trợ soạn câu trả lời Exit ticket và chạy script đo số LiDAR. Cách kiểm lại: mọi con số đối chiếu với `ket-qua/track_health_0N.csv`, `audit_log.csv`, `goi_seq03.md`, `goi_seq04.md`; hai cờ seq 04 do mình tự mở ảnh trên CVAT xác nhận.
