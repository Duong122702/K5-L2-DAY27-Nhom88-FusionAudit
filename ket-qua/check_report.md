# Bảng đúng/sai của bộ kiểm tra · Day 27

Cờ báo đếm từ `ket-qua/flags_0N.csv` (ngưỡng commit `ca2f245`). Đã xem / Đúng / Sai lấy từ `audit_log.csv` và Gói seq của chủ sequence.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | chờ Gói 01 | | | | cam03 frame 8–19, 1,10° |
| calib_step | 02 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| calib_step | 03 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| calib_step | 04 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| moving_only | 01 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| moving_only | 02 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9, xe chạy lệch hơn xe đỗ 9,7 px; ảnh f2: T10 (chạy) lệch ~80 px, T5/T1 (đỗ) ôm khít → đồng bộ; T8 f12 còn lệch 74 px (lỗi kéo quá frame 9) |
| moving_only | 04 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| size_plausible | 01 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| size_plausible | 02 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| size_plausible | 03 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | T5 l = 9,50 m nhưng điểm LiDAR chỉ trải 4,77 m; ảnh cam01 f8: xe con, hộp thừa hai đầu → LBL |
| size_drift | 01 | 1 | chờ Gói 01 | | | | T3 frame 10–19, dài hơn 25% so với các frame đầu |
| size_drift | 02 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| size_drift | 03 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| size_drift | 04 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| implied_speed | 01 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| implied_speed | 02 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | T4 và T6 frame 11–12, 84 m/s; ảnh cam03 f11–12: T4/T6 đổi ID (kéo dài frame 12–19) → LBL |
| implied_speed | 04 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| no_support | 01 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| no_support | 02 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| no_support | 03 | 0 | 0 | 0 | 0 | 0/0 | không có cờ |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | T90 frame 4–11: 0 điểm LiDAR 8/8 frame; ảnh cam01 f7: đường trống → box ma LBL/MDL |

Ngoài 6 luật: `yaw_flip` seq 03 có 1 cờ (T2 frame 6–9) — đã xem 1, đúng 1, sai 0, precision 1/1: ảnh cam01 f5→f6 mũi hộp quay sang đầu xa trong khi xe đứng yên → LBL.

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: sequence 02 không có cờ nào ở cả 6 luật. Số đo của nó đều nằm trong ngưỡng với khoảng cách rộng: median_residual 1,4–4,6 px (lớn nhất T8 4,6 px) < moving_px 6,0; speed_ms xe đỗ 0,41–0,57 m/s và xe chạy 8,64–13,06 m/s, tách xa moving_speed_ms 3,0; l_mean 4,21–4,63 m nằm trong 3,0–6,0; size_cv = 0 và max_yaw_jump_deg = 0 ở cả 10 track. Không chỉnh ngưỡng vì seq 02: không giá trị nào nằm sát ngưỡng nên seq 02 sạch không phải do ngưỡng quá lỏng.

Phân biệt đồng bộ và calibration:

- Đồng bộ (seq 03): xe đỗ track T5 lệch 2 px, xe chạy track T10 lệch 80 px trên cam05 frame 2 (cờ frame 0–9; T8 frame 12 còn lệch 74 px). Cả sequence trên cam05: xe đỗ trung vị 2,1 px, xe chạy 9,6 px; cam01 và cam03 hai nhóm lệch nhau dưới 1 px → chỉ cam05 lệch đồng bộ.
- Calibration (seq 01, cam03 frame 8–19, 1,10°): xe đỗ track … lệch … px, xe chạy track … lệch … px — chờ Gói 01.
