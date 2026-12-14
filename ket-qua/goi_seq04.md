# Gói seq 04 · chủ: Minh (P2)

## A. Dòng audit_log (→ Trần Anh dán vào ket-qua/audit_log.csv)
```csv
sequence_04,8,5,cam01,P2,size_plausible l=9.50 m (9 xe khác 4.25-4.79 m); điểm LiDAR trong box chỉ trải 4.77 m,Xe con ~4.8 m; hộp thừa ~2.4 m mỗi đầu ra mặt đường; cờ ĐÚNG; LBL - vẽ lại l ~4.8 m
sequence_04,7,90,cam01,P2,no_support f4-11 (0 điểm LiDAR 8/8 frame; nới box 1 m vẫn 0; không khớp detection 2D),Dưới hộp là đường trống không có xe; cờ ĐÚNG; box ma LBL/MDL - xóa track 90 f4-11
```
(2/6 lượt; T5 1 lượt, T90 1 lượt)

## B. Bảng check_report cho seq này (→ Trần Anh)
| Luật | Cờ báo | Đã xem | Đúng | Sai | Precision |
| --- | ---: | ---: | ---: | ---: | --- |
| calib_step | 0 | 0 | 0 | 0 | 0/0 |
| moving_only | 0 | 0 | 0 | 0 | 0/0 |
| size_plausible | 1 | 1 | 1 | 0 | 1/1 |
| size_drift | 0 | 0 | 0 | 0 | 0/0 |
| implied_speed | 0 | 0 | 0 | 0 | 0/0 |
| no_support | 1 | 1 | 1 | 0 | 1/1 |

Seq04 không có dấu hiệu calibration hay đồng bộ: median_residual xe đỗ T1–T4, T6 = 1,7–4,1 px, xe chạy T7–T10 = 1,5–4,4 px (track_health_04.csv); riêng T5 8,5 px do box dài sai.

## C. 3 dòng qc6 (→ Huy dán vào ket-qua/qc6.csv)
```csv
sequence_04,cam01,,khong,2,0,LBL,Rework,vẽ lại T5 f0-19 l ~4.8 m và xóa T90 f4-11; chạy lại size_plausible + no_support phải 0 cờ
sequence_04,cam03,,khong,1,0,LBL,Rework,T5 lọt mép cam03 (x 1818-1920); vẽ lại T5 f0-19 l ~4.8 m rồi chạy lại size_plausible
sequence_04,cam05,,khong,2,0,LBL,Rework,vẽ lại T5 f0-19 l ~4.8 m và xóa T90 f4-11; chạy lại size_plausible + no_support phải 0 cờ
```

## D. Dòng decision (→ Huy dán vào ket-qua/decision.md)
| sequence_04 | track T5 frame 0–19 (cam01, cam05, mép cam03) | Rework (LBL) | l = 9,50 m so với 4,25–4,79 m của 9 xe khác; điểm LiDAR chỉ trải 4,77 m; ảnh cam01 f8 là xe con | Vẽ lại l ≈ 4,8 m; chạy lại size_plausible = 0 cờ thì Release |
| sequence_04 | track T90 frame 4–11 (cam01, cam05) | Rework (LBL/MDL) | 0 điểm LiDAR ở 8/8 frame, nới box 1 m vẫn 0; ảnh cam01 f7 là đường trống | Xóa track 90; chạy lại no_support = 0 cờ thì Release |

## E. Một câu cho slide (→ Minh)
- Cờ đúng đáng kể nhất: seq04 T5 — box dài 9,50 m nhưng điểm LiDAR chỉ phủ 4,77 m, ảnh cam01 frame 8 xác nhận là xe con bị vẽ thừa ~2,4 m mỗi đầu (LBL).
