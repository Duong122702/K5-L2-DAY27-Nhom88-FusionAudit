# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03 từ frame 8 đến 19 (calibration) | Rework (SNS) | cam03 lệch bậc 1,10° (log 0,9°) > 0,5°; ảnh frame 8: xe đỗ T2 và xe chạy T10 cùng lệch ~10–15 px, frame 7 T2 ôm khít | Hiệu chỉnh lại extrinsic cam03 từ frame 8; chạy lại calib_step = 0 cờ thì Release |
| sequence_01 | track T3 frame 10–19 (cam01, cam05) | Rework (LBL) | l nhảy 4,35 → 5,44 m (+25%, size_cv 0,111) khi xe đứng yên 0,58 m/s; ảnh cam01 f10 hộp thừa ~1 m | Vẽ lại l ≈ 4,35 m; chạy lại size_drift = 0 cờ thì Release |
| sequence_02 | cam01, cam03, cam05, frame 0–19 | Release | 0 cờ ở cả 6 luật; calib_log không đổi suốt 20 frame; residual xe đỗ/xe chạy trung vị cam01 1,7/2,3 px, cam03 1,6/3,1 px, cam05 2,1/2,5 px (chênh ≤ 1,5 px < moving_px 6) | — |
| sequence_03 | cam05 (đồng bộ), từ frame 0, chưa xác định frame cuối | Rework (SNS) | xe chạy T10 lệch 80 px, xe đỗ T5 lệch 2 px ở frame 2; T8 còn lệch 74 px ở frame 12 | Đồng bộ lại timestamp, moving_only trên frame 0-19 không còn cờ |
| sequence_03 | track T2, frame 6-9 | Rework (LBL) | yaw đổi 180° giữa frame 5 và 6, xe đỗ 0,48 m/s | Sửa yaw, size_drift không còn cờ yaw_flip |
| sequence_03 | track T4 và T6, frame 12-19 | Rework (LBL) | T4 nhảy x 23,0 → 31,5 m giữa frame 11 và 12 (84 m/s), T6 ngược lại | Đổi lại ID, implied_speed không còn cờ |
| sequence_04 | track T5 frame 0–19 (cam01, cam05, mép cam03) | Rework (LBL) | l = 9,50 m so với 4,25–4,79 m của 9 xe khác; điểm LiDAR chỉ trải 4,77 m; ảnh cam01 f8 là xe con | Vẽ lại l ≈ 4,8 m; chạy lại size_plausible = 0 cờ thì Release |
| sequence_04 | track T90 frame 4–11 (cam01, cam05) | Rework (LBL/MDL) | 0 điểm LiDAR ở 8/8 frame, nới box 1 m vẫn 0; ảnh cam01 f7 là đường trống | Xóa track 90; chạy lại no_support = 0 cờ thì Release |
| sequence_05 | cam01 từ frame 12 đến 19 (calibration) | Rework (SNS) | cam01 lệch bậc 0,75° (log 0,7°) > 0,5°; ảnh frame 14: xe đỗ T4 lệch 15 px, xe chạy T9 lệch 14 px; frame 11 T4 3 px | Hiệu chỉnh lại extrinsic cam01 từ frame 12; chạy lại calib_step = 0 cờ thì Release |
| sequence_05 | track T3 và T8, frame 15–19 | Rework (LBL) | T3 nhảy x 18,9 → 13,6 m giữa frame 14 và 15 (95 m/s), T8 ngược lại 14,3 → 18,9 m (91 m/s); ảnh cam03 frame 15: hai ID tráo xe | Đổi lại ID T3/T8 frame 15–19; chạy lại implied_speed = 0 cờ thì Release |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
