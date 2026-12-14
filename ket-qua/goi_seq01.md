# Gói seq 01 · chủ: Lead (P5)

Cách kiểm: mở task D27-Nhom88-seq01 trên CVAT (v2.85.0, chiếu cuboid lên ảnh camera). Với cờ calibration, so hộp chiếu với thân xe trên cam03 ở frame 7 (trước bậc) và frame 8 (sau bậc), xe đỗ so với xe chạy trong cùng ảnh. Với cờ size_drift, so hộp track 3 ở frame 9 và frame 10. Số px dự đoán tính từ `calib_log.json` (góc quay cam03 đổi 0,9° từ frame 8, fx = 1000).

Quỹ: 6/6 lượt (track 2: 2 lượt, track 3: 2 lượt, track 7: 1, track 10: 1).

## A. Dòng audit_log (→ Trần Anh dán vào ket-qua/audit_log.csv)

```csv
sequence_01,7,2,cam03,P5,calib_step: frame tham chiếu trước bậc (cờ f8-19),"T2 (đỗ) hộp ôm khít thân xe, lệch < 5 px"
sequence_01,8,2,cam03,P5,calib_step: 1.10 deg từ frame 8,"T2 (đỗ) hộp lệch khỏi thân xe ~10-15 px, frame 7 còn khít: nhảy bậc; cờ đúng"
sequence_01,8,10,cam03,P5,calib_step: so xe chạy với xe đỗ,"T10 (chạy 13,4 m/s) lệch cỡ bằng T2 (đỗ) ~10-15 px: lệch không phụ thuộc tốc độ → calibration, không phải đồng bộ; cờ đúng"
sequence_01,8,7,cam01,P5,calib_step: kiểm camera không có cờ,"Không thấy được xe/hộp T7 trên cam01 frame 8 (xe ở ~36 m): không xác nhận được cam01"
sequence_01,9,3,cam01,P5,size_drift: frame tham chiếu l=4.35 m,"T3 (đỗ) hộp ôm vừa xe"
sequence_01,10,3,cam01,P5,size_drift: l 4.35 → 5.44 m (+25%),"Hộp T3 dài thừa ~1 m khỏi xe, xe đứng yên, w/h không đổi; cờ đúng, LBL"
```

## B. Bảng check_report cho seq này (→ Trần Anh)

| Luật | Cờ báo | Đã xem | Đúng | Sai | Precision |
| --- | ---: | ---: | ---: | ---: | --- |
| calib_step | 1 | 1 | 1 | 0 | 1/1 |
| moving_only | 0 | 0 | 0 | 0 | 0/0 |
| size_plausible | 0 | 0 | 0 | 0 | 0/0 |
| size_drift | 1 | 1 | 1 | 0 | 1/1 |
| implied_speed | 0 | 0 | 0 | 0 | 0/0 |
| no_support | 0 | 0 | 0 | 0 | 0/0 |

Xe đỗ track T2 lệch ~10–15 px, xe chạy track T10 lệch ~10–15 px (cỡ bằng nhau), trên cam03 frame 8; frame 7 cùng camera T2 còn ôm khít (< 5 px). Lệch nhảy bậc từ frame 8 rồi giữ nguyên tới frame 19, không phụ thuộc tốc độ → **calibration** (SNS), không phải đồng bộ. Tính từ `calib_log.json`: góc cam03 đổi 0,9° ở frame 8, dự đoán xe đỗ T2/T4/T6 lệch 16–18 px, xe chạy T10 17–18 px.

## C. 3 dòng qc6 (→ Huy dán vào ket-qua/qc6.csv)

```csv
sequence_01,cam01,,khong,1,0,LBL,Rework,"Vẽ lại T3 frame 10-19 về l ≈ 4,35 m như frame 0-9, chạy lại size_drift không còn cờ"
sequence_01,cam03,8,khong,1,0,SNS,Rework,"Hiệu chỉnh lại extrinsic cam03 từ frame 8 (đang lệch 0,9-1,1° ≈ 10-19 px > 0,5°), chạy lại calib_step không còn cờ và T2 frame 8 ôm khít"
sequence_01,cam05,,khong,0,0,LBL,Rework,"T3 thấy trên cam05 (u ≈ 742): vẽ lại T3 frame 10-19 về l ≈ 4,35 m, chạy lại size_drift không còn cờ"
```

## D. Dòng decision (→ Huy dán vào ket-qua/decision.md)

| sequence_01 | cam03 từ frame 8 đến 19 (calibration) | Rework (SNS) | cam03 lệch bậc 1,10° (log 0,9°) > 0,5°; ảnh frame 8: xe đỗ T2 và xe chạy T10 cùng lệch ~10–15 px, frame 7 T2 ôm khít | Hiệu chỉnh lại extrinsic cam03 từ frame 8; chạy lại calib_step = 0 cờ thì Release |
| sequence_01 | track T3 frame 10–19 (cam01, cam05) | Rework (LBL) | l nhảy 4,35 → 5,44 m (+25%, size_cv 0,111) khi xe đứng yên 0,58 m/s; ảnh cam01 f10 hộp thừa ~1 m | Vẽ lại l ≈ 4,35 m; chạy lại size_drift = 0 cờ thì Release |

## E. Một câu cho slide (→ Minh)

- Cờ đúng đáng kể nhất: seq01 cam03 từ frame 8 — xe đỗ T2 và xe chạy T10 cùng lệch ~10–15 px (frame 7 còn khít), lệch không phụ thuộc tốc độ nên là calibration (bậc 1,10° > 0,5°), không phải đồng bộ.
