# Báo cáo cá nhân — PhamQuangHuy-2A202604055

## 1. Thông tin thành viên

- Họ tên: Phạm Quang Huy
- MSSV: 2A202604055
- Email: huyde1357@gmail.com
- Bí danh & vai trò trong nhóm: P4 · Trưởng QC. Chủ sequence 03 (≤ 6 lượt mở ảnh), gộp `qc6.csv` và `decision.md`.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đồng ý `yaw_jump_deg: 120`. 40/41 track có max_yaw_jump_deg = 0, chỉ 03/T2 nhảy 180°. Ngưỡng 120 bắt được lật đầu 180° mà không bắt xe rẽ, và cờ T2 frame 6–9 đúng trên ảnh. Đồng ý `v_max_car_ms: 30`. Tốc độ giữa hai frame lớn nhất hợp lệ là 14,1 m/s, sau đó nhảy lên 84,5 m/s ở 03/T4 và 03/T6 frame 12. Ngưỡng 30 nằm giữa khoảng trống này, và cả hai cờ đều đúng là đổi ID (2/2).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq 03 / frame 2 / T10 / cam05, cờ `moving_only` ĐÚNG. Xe chạy T10 lệch rõ khỏi thân xe, khoảng 80 px, trong khi xe đỗ T5 và T1 trong cùng ảnh ôm khít (T5 lệch 2 px). Chỉ xe chạy lệch nên đây là lỗi đồng bộ cam05 (SNS). Các cờ khác của seq 03 cũng đúng: `yaw_flip` T2 frame 6–9 và `implied_speed` T4/T6 frame 11–12 (84 m/s, đổi ID). Precision seq 03: 4/4, dùng 6/6 lượt.
- Một lần đổi ý khi thấy số liệu mới: cờ `moving_only` seq 03 chỉ báo cam05 frame 0–9, nên lúc đầu tôi nghĩ lỗi đồng bộ chỉ nằm trong đoạn đó. Tôi dùng một lượt kiểm ngoài khoảng cờ và thấy T8 ở frame 12 vẫn lệch 74 px khỏi thân xe. Vì vậy tôi đổi đơn vị quyết định thành "cam05 từ frame 0, chưa xác định frame cuối", và đặt điều kiện mở lại là chạy `moving_only` trên cả frame 0–19.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trong cùng một ảnh. Lỗi đồng bộ thì xe đỗ vẫn khớp, chỉ xe chạy lệch: seq 03 cam05 frame 2 có T5 (đỗ) lệch 2 px, T10 (chạy) lệch 80 px. Lỗi calibration thì xe đỗ và xe chạy lệch như nhau.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `flags_03.csv`: 4 cờ, checked = yes, correct = yes (commit `22ef78a`).
  - `goi_seq03.md`: 6 dòng audit_log reviewer P4 (T10 f2 cam05, T2 f5–f6 cam01, T4 f11 và T6 f12 cam03, T8 f12 cam05) và bảng check_report seq 03.
  - `qc6.csv`: 3 dòng seq 03 (cam01 và cam03 Rework LBL, cam05 Rework SNS với `sync_signature = co`). Gộp thêm 3 dòng seq 04 (commit `2c8b4eb`).
  - `decision.md`: 3 dòng seq 03 (cam05 đồng bộ, T2 yaw frame 6–9, T4/T6 đổi ID frame 12–19). Gộp thêm 2 dòng seq 04 (T5, T90).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở **đồng bộ thời gian** giữa camera và LiDAR, mã **SNS**. Xe đỗ khớp chứng tỏ phép chiếu (calibration) vẫn đúng. Xe chạy lệch vì ảnh và point cloud được chụp cách nhau một khoảng Δt, trong lúc đó xe đã đi thêm v·Δt. Seq 03 của tôi là đúng trường hợp này: trên cam05 frame 2, xe đỗ T5 lệch 2 px còn xe chạy T10 lệch 80 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Seq 05 là dữ liệu hold-out, dùng để đo ngưỡng hoạt động thế nào trên một lô mới. Nếu xem cờ seq 05 rồi mới sửa ngưỡng, ngưỡng sẽ bị chỉnh theo chính dữ liệu dùng để chấm, và precision trên seq 05 đẹp giả. Tag `lock-d27` ghi lại commit chứa ngưỡng trước khi chạy seq 05, làm bằng chứng để coach chấm đúng ngưỡng đó. Vì vậy seq 05 chỉ được chạy đúng một lần.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có hai nguyên nhân: (1) **đổi ID** giữa hai xe gần nhau; (2) **box của một frame bị đặt sai vị trí** trong khi xe thật không nhảy. Để phân biệt, mở ảnh ở frame k+1, ngay sau bước nhảy. Nếu hộp mang ID đó đang ôm một xe khác thì là đổi ID. Nếu hộp nằm trên mặt đường trống còn xe cũ vẫn ở chỗ cũ thì là box đặt sai. Cả hai đều là lỗi nhãn LBL. Seq 03 của tôi là trường hợp đổi ID: ở frame 12, xe xanh lá mang ID T6 còn T4 chuyển sang xe phía sau (84 m/s).

> Ghi chú: phần trả lời do Phạm Quang Huy nêu ý, trưởng nhóm (P5) dùng Claude Code chép lại thành văn bản. Số liệu đối chiếu với `ket-qua/goi_seq03.md`, `audit_log.csv`, `thresholds.yaml`.
