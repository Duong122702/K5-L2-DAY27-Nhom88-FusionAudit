# Gói seq 05 (hold-out) · chủ: Thanh (P1)

Chạy `fusion_checks_l2.py` đúng một lần với ngưỡng ở tag `lock-d27`: 3 cờ. Cách kiểm: mở task D27-NHOM88-seq05 trên CVAT (v2.85.0, chiếu cuboid lên ảnh camera). Với cờ calibration, so hộp chiếu với thân xe trên cam01 frame 14, xe đỗ T4 so với xe chạy T9 trong cùng ảnh. Với cờ implied_speed, so hộp T3 và T8 ở frame 14 và 15. Số px lấy từ độ lệch hình chiếu mà `scripts/fusion_checks_l2.py` tính (không tốn lượt); góc quay lấy từ `calib_log.json`.

Quỹ: 4/6 lượt (track 4: 1, track 9: 1, track 3: 1, track 8: 1).

## A. Dòng audit_log (→ Trần Anh dán vào ket-qua/audit_log.csv)

```csv
sequence_05,14,4,cam01,P1,calib_step: 0.75 deg từ frame 12,"T4 (đỗ 0,6 m/s) hộp dời sang trái so với thân xe, không lệch dọc; script đo 15 px ngang, 2 px dọc (frame 11: 3 px): nhảy bậc từ frame 12; cờ đúng"
sequence_05,14,9,cam01,P1,calib_step: so xe chạy với xe đỗ,"T9 (chạy 11,2 m/s) cũng dời sang trái, cỡ bằng T4 (script 14 px so với 15 px): lệch không phụ thuộc tốc độ → calibration, không phải đồng bộ; cờ đúng"
sequence_05,14,3,cam03,P1,implied_speed: 95 m/s,"T3 ôm xe màu vàng bên phải ảnh cam03"
sequence_05,15,8,cam03,P1,implied_speed: 91 m/s,"T3 nhảy sang xe khác, T8 nhảy sang xe vàng của T3: đổi ID T3/T8 từ frame 15; cờ đúng"
```

## B. Bảng check_report cho seq này (→ Trần Anh)

| Luật | Cờ báo | Đã xem | Đúng | Sai | Precision |
| --- | ---: | ---: | ---: | ---: | --- |
| calib_step | 1 | 1 | 1 | 0 | 1/1 |
| moving_only | 0 | 0 | 0 | 0 | — |
| size_plausible | 0 | 0 | 0 | 0 | — |
| size_drift | 0 | 0 | 0 | 0 | — |
| implied_speed | 2 | 2 | 2 | 0 | 2/2 |
| no_support | 0 | 0 | 0 | 0 | — |

Xe đỗ track T4 lệch 15 px, xe chạy track T9 lệch 14 px, trên cam01 frame 14 (frame 11: T4 3 px, T9 1 px).
Cả cam01 frame 12–19: xe đỗ trung vị 13,5 px, xe chạy 11,4–12,5 px; frame 10–11 cả hai nhóm 1,4–2,8 px. `calib_log.json`: góc quay cam01 đổi 0,7° từ frame 12 (cam03, cam05 đổi 0,01°). cam03 và cam05 mọi xe lệch 0–5 px.

## C. 3 dòng qc6 (→ Huy dán vào ket-qua/qc6.csv)

```csv
sequence_05,cam01,12,khong,3,0,SNS,Rework,"Hiệu chỉnh lại extrinsic cam01 từ frame 12 (đang lệch 0,75° ≈ 13 px > 0,5°) và đổi lại ID T3/T8 frame 15-19, chạy lại calib_step và implied_speed không còn cờ"
sequence_05,cam03,,khong,2,0,LBL,Rework,"Đổi lại ID T3/T8 frame 15-19, chạy lại implied_speed không còn cờ"
sequence_05,cam05,,khong,2,0,LBL,Rework,"Đổi lại ID T3/T8 frame 15-19, chạy lại implied_speed không còn cờ"
```

## D. Dòng decision (→ Huy dán vào ket-qua/decision.md)

| sequence_05 | cam01 từ frame 12 đến 19 (calibration) | Rework (SNS) | cam01 lệch bậc 0,75° (log 0,7°) > 0,5°; ảnh frame 14: xe đỗ T4 lệch 15 px, xe chạy T9 lệch 14 px; frame 11 T4 3 px | Hiệu chỉnh lại extrinsic cam01 từ frame 12; chạy lại calib_step = 0 cờ thì Release |
| sequence_05 | track T3 và T8, frame 15–19 | Rework (LBL) | T3 nhảy x 18,9 → 13,6 m giữa frame 14 và 15 (95 m/s), T8 ngược lại 14,3 → 18,9 m (91 m/s); ảnh cam03 frame 15: hai ID tráo xe | Đổi lại ID T3/T8 frame 15–19; chạy lại implied_speed = 0 cờ thì Release |

## E. Một câu cho slide (→ Minh)

- Hold-out seq 05: 3/3 cờ đúng với ngưỡng đã khóa, gồm calibration cam01 từ frame 12 (xe đỗ T4 lệch 15 px, xe chạy T9 lệch 14 px, ≈ 0,75°) và đổi ID T3/T8 từ frame 15 (95 và 91 m/s).
