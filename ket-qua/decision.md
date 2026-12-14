# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_03 | cam05 (đồng bộ), từ frame 0, chưa xác định frame cuối | Rework (SNS) | xe chạy T10 lệch 80 px, xe đỗ T5 lệch 2 px ở frame 2; T8 còn lệch 74 px ở frame 12 | Đồng bộ lại timestamp, moving_only trên frame 0-19 không còn cờ |
| sequence_03 | track T2, frame 6-9 | Rework (LBL) | yaw đổi 180° giữa frame 5 và 6, xe đỗ 0,48 m/s | Sửa yaw, size_drift không còn cờ yaw_flip |
| sequence_03 | track T4 và T6, frame 12-19 | Rework (LBL) | T4 nhảy x 23,0 → 31,5 m giữa frame 11 và 12 (84 m/s), T6 ngược lại | Đổi lại ID, implied_speed không còn cờ |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
