# Báo cáo cá nhân — NguyenVietMinh-2A202604043

## 1. Thông tin thành viên

- Họ tên: Nguyễn Việt Minh
- MSSV: 2A202604043
- Email: ...
- Bí danh & vai trò trong nhóm: P2 · Người chạy lệnh — chủ sequence 04 (≤ 6 lượt mở ảnh) và làm 5 slide `ket-qua/present.pdf`

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đồng ý giữ `car_size_range` l = 3,0–6,0 m của Thanh — l_mean 40/41 track nằm trong 4,21–4,90 m, chỉ 04/T5 = 9,50 m vượt; ngưỡng này bắt đúng T5 (đã xác nhận trên ảnh, precision 1/1). Đồng ý `no_support_frames: 3` — 04/T90 có 0 điểm LiDAR ở 8/8 frame, vượt xa 3 frame liền; cờ đúng 1/1.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq 04 / frame 8 / T5 / cam01 — cờ `size_plausible` ĐÚNG: box dài 9,50 m (9 xe khác 4,25–4,79 m) nhưng trên ảnh là xe con, hộp thừa hai đầu ra mặt đường; điểm LiDAR trong box chỉ trải 4,77 m → LBL, vẽ lại l ≈ 4,8 m. Lượt thứ hai: seq 04 / frame 7 / T90 / cam01 — cờ `no_support` ĐÚNG: 0 điểm LiDAR ở 8/8 frame, ảnh là đường trống → box ma (LBL/MDL), xóa track. Precision seq 04: 2/2.
- Một lần đổi ý khi thấy số liệu mới: lúc chỉ có số LiDAR (T5: điểm trong box chỉ trải 4,77 m trên box 9,50 m; T90: 0 điểm kể cả nới box 1 m) mình để seq 04 ở **Hold** vì Rework cần lỗi đã xác nhận bằng lượt mở ảnh; sau khi mở ảnh cam01 (f8: xe con thừa hai đầu; f7: đường trống) mình đổi sang **Rework LBL** cho T5 và T90.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: ...

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `flags_04.csv` dòng 2–3 (checked = yes, correct = yes); `audit_log.csv` 2 dòng seq 04 reviewer P2 (T5 f8, T90 f7); `check_report.md` dòng size_plausible 04 và no_support 04 (1/1); `goi_seq04.md` (3 dòng qc6 seq 04 Rework LBL + 2 dòng decision T5, T90 gửi Huy gộp vào `qc6.csv`, `decision.md`); `present.pdf` (5 slide)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: ...
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: ...
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: ...
