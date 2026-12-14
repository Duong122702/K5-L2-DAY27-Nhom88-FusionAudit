# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_03 | cam05 (đồng bộ), từ frame 0, chưa xác định frame cuối | Rework (SNS) | xe chạy T10 lệch 80 px, xe đỗ T5 lệch 2 px ở frame 2; T8 còn lệch 74 px ở frame 12 | Đồng bộ lại timestamp, moving_only trên frame 0-19 không còn cờ |
| sequence_03 | track T2, frame 6-9 | Rework (LBL) | yaw đổi 180° giữa frame 5 và 6, xe đỗ 0,48 m/s | Sửa yaw, size_drift không còn cờ yaw_flip |
| sequence_03 | track T4 và T6, frame 12-19 | Rework (LBL) | T4 nhảy x 23,0 → 31,5 m giữa frame 11 và 12 (84 m/s), T6 ngược lại | Đổi lại ID, implied_speed không còn cờ |
| sequence_04 | track T5 frame 0–19 (cam01, cam05, mép cam03) | Rework (LBL) | l = 9,50 m so với 4,25–4,79 m của 9 xe khác; điểm LiDAR chỉ trải 4,77 m; ảnh cam01 f8 là xe con | Vẽ lại l ≈ 4,8 m; chạy lại size_plausible = 0 cờ thì Release |
| sequence_04 | track T90 frame 4–11 (cam01, cam05) | Rework (LBL/MDL) | 0 điểm LiDAR ở 8/8 frame, nới box 1 m vẫn 0; ảnh cam01 f7 là đường trống | Xóa track 90; chạy lại no_support = 0 cờ thì Release |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
