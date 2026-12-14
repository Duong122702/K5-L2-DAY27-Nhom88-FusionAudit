# Báo cáo cá nhân — PhamTranAnh-2A202604057

## 1. Thông tin thành viên

- Họ tên: Phạm Trần Anh
- MSSV: 2A202604057
- Email: trananhpham512@gmail.com
- Bí danh & vai trò trong nhóm: P3 · Trưởng nhật ký. Chủ sequence 02, giữ quỹ 30 lượt (`audit_log.csv`, `check_report.md`).

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đồng ý `moving_px: 6.0` và `moving_speed_ms: 3.0`. Ở seq 02, residual trung vị của xe đỗ và xe chạy chỉ chênh ≤ 1,5 px ở cả 3 camera (cam01 1,7 / 2,3 px, cam03 1,6 / 3,1 px, cam05 2,1 / 2,5 px), thấp hơn xa ngưỡng 6 px. Tốc độ xe đỗ 0,41–0,57 m/s và xe chạy 8,64–13,06 m/s đều cách xa ngưỡng 3,0 m/s, nên không có track nào bị xếp nhầm nhóm.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq 02 không có cờ nào ở cả 6 luật (`flags_02.csv` trống), nên tôi không dùng lượt mở ảnh nào cho seq 02. Để hiểu cờ đồng bộ, tôi đọc lượt của nhóm ở seq 03 / frame 2 / cam05 trong `audit_log.csv`: xe đỗ T5 lệch 2 px, xe chạy T10 lệch 80 px, cờ `moving_only` đúng.
- Một lần đổi ý khi thấy số liệu mới: khi seq 02 ra 0 cờ, lúc đầu tôi nghi ngưỡng đặt quá lỏng nên bỏ sót lỗi. Xem `track_health_02.csv` thì mọi giá trị đều cách ngưỡng xa: median_residual 1,4–4,6 px so với 6, l_mean 4,21–4,63 m nằm trong 3,0–6,0 m, size_cv và max_yaw_jump_deg đều bằng 0 ở cả 10 track. `calib_log.json` cũng không đổi suốt 20 frame. Vì vậy tôi kết luận seq 02 sạch thật chứ không phải do ngưỡng lỏng, và cả 3 camera được Release.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trong cùng một ảnh. Lỗi đồng bộ thì xe đỗ vẫn khớp, chỉ xe chạy lệch: seq 03 cam05 có T5 lệch 2 px, T10 lệch 80 px. Lỗi calibration thì xe đỗ và xe chạy lệch như nhau: seq 01 cam03 có T2 và T10 cùng lệch khoảng 10–15 px.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: tôi kiểm lát seq 02 và xác nhận seq này sạch (0 cờ, 0 lượt mở ảnh). Các dòng seq 02 trong `check_report.md` (6 luật, đều 0/0, cùng đoạn "sequence sạch"), trong `qc6.csv` (3 dòng Release) và trong `decision.md` do các thành viên khác ghi vào repo; tôi không có commit riêng.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở **đồng bộ thời gian** giữa camera và LiDAR, mã **SNS**. Nếu calibration sai thì xe đỗ cũng phải lệch. Ở đây xe đỗ khớp, chứng tỏ calibration đúng. Xe chạy lệch vì ảnh được chụp lệch một khoảng Δt so với point cloud, trong lúc đó xe đã đi thêm một đoạn.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Seq 05 là dữ liệu hold-out, dùng để kiểm tra ngưỡng đặt từ seq 01–04 có dùng được cho lô mới hay không. Nếu xem cờ seq 05 rồi mới sửa ngưỡng, ngưỡng sẽ "học" theo chính dữ liệu kiểm tra. Khi đó precision trên seq 05 đẹp giả và không còn phản ánh đúng chất lượng của ngưỡng.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có hai nguyên nhân: (1) **đổi ID**, khi hai xe gần nhau bị tráo `track_id`; (2) **box một frame bị đặt sai vị trí**, trong khi xe thật không di chuyển nhanh như vậy. Để phân biệt, mở ảnh ở frame ngay sau bước nhảy. Nếu hộp mang ID đó đang ôm một xe khác thì là đổi ID. Nếu hộp nằm trên mặt đường trống còn xe cũ vẫn ở chỗ cũ thì là box đặt sai. Cả hai đều là lỗi nhãn LBL.

> Ghi chú: phần trả lời do Phạm Trần Anh nêu ý, trưởng nhóm (P5) dùng Claude Code chép lại thành văn bản. Số liệu đối chiếu với `ket-qua/track_health_02.csv`, `flags_02.csv`, `audit_log.csv`, `thresholds.yaml`.
