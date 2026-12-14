# Gói seq 03 · chủ: Huy (P4)

Cách kiểm: mình mở task D27-NHOM88-seq03 trên CVAT, bật ảnh camera và xem đúng các frame trong bảng dưới. Với cờ đồng bộ, mình so hộp chiếu trên ảnh với thân xe, xe chạy so với xe đỗ trong cùng ảnh. Với lỗi yaw và đổi ID, mình so hai frame liền nhau. Số px và toạ độ lấy bằng hàm trong `scripts/`.

Quỹ: 6/6 lượt (6 ảnh frame + camera).

## A. Dòng audit_log (gửi Trần Anh)

```csv
sequence_03,2,10,cam05,P4,moving_only: moving-static 9.7 px,"T10 (chạy) hộp lệch rõ khỏi thân xe, khoảng 80 px; T5 và T1 (đỗ) cùng ảnh ôm khít; cờ đúng"
sequence_03,5,2,cam01,P4,yaw_flip: frame tham chiếu,"mũi hộp ở đầu gần bên trái"
sequence_03,6,2,cam01,P4,yaw_flip: frame 6-9,"mũi hộp quay sang đầu xa, xe đứng yên; cờ đúng"
sequence_03,11,4,cam03,P4,implied_speed: 84 m/s,"T4 ôm xe xanh lá"
sequence_03,12,6,cam03,P4,implied_speed: 84 m/s,"xe xanh lá giờ mang T6, T4 sang xe phía sau: đổi ID; cờ đúng"
sequence_03,12,8,cam05,P4,moving_only: kiểm ngoài khoảng cờ,"T8 vẫn lệch khỏi thân xe (74 px): lỗi kéo dài quá frame 9"
```

## B. Bảng check_report (gửi Trần Anh)

| Luật | Cờ báo | Đã xem | Đúng | Sai | Precision |
| --- | ---: | ---: | ---: | ---: | --- |
| calib_step | 0 | 0 | 0 | 0 | — |
| moving_only | 1 | 1 | 1 | 0 | 1/1 |
| size_plausible | 0 | 0 | 0 | 0 | — |
| size_drift (cờ yaw_flip) | 1 | 1 | 1 | 0 | 1/1 |
| implied_speed | 2 | 2 | 2 | 0 | 2/2 |
| no_support | 0 | 0 | 0 | 0 | — |

Xe đỗ track T5 lệch 2 px, xe chạy track T10 lệch 80 px, trên cam05 frame 2.
Cả sequence, cam05: xe đỗ trung vị 2,1 px, xe chạy 9,6 px. cam01 và cam03 hai nhóm lệch nhau dưới 1 px.

## C, D. qc6 và decision

Đã điền thẳng vào `ket-qua/qc6.csv` và `ket-qua/decision.md`.

## E. Một câu cho slide (gửi Minh)

- Cờ implied_speed đúng: T4 và T6 đổi ID từ frame 12 đến 19 (84 m/s), rộng hơn khoảng cờ 11-12.
