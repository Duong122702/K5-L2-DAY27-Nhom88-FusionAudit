# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom88 (K5 · L2)
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

Nhóm chia việc theo sequence: mỗi sequence do một người phụ trách trọn vẹn, từ mở ảnh, ghi cờ đến dòng QC. Mỗi sequence được tối đa 6 lượt mở ảnh.

| Bí danh | Thành viên | Sequence | Việc chung |
| --- | --- | --- | --- |
| P1 | Lê Đức Thanh | 05 (hold-out) | Chốt ngưỡng, sinh cờ 01–04 |
| P2 | Nguyễn Việt Minh | 04 | 5 slide `present.pdf` |
| P3 | Phạm Trần Anh | 02 | `audit_log.csv`, `check_report.md` |
| P4 | Phạm Quang Huy | 03 | `qc6.csv`, `decision.md` |
| P5 | Cao Văn Dương | 01 | `TEAM.md`, T1, tag `lock-d27`, báo cáo nhóm |

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27` (commit `d20b984`): xem `ket-qua/thresholds.yaml`. Ngưỡng đặt ở đuôi phân bố của 41 track (sequence 01–04), không đặt sát trung vị:
  - `calib_deg 0.5`: giữ theo tiêu chí lô.
  - `moving_speed_ms 3.0`: nằm trong khoảng trống giữa xe đỗ (≤ 0,75 m/s) và xe chạy (≥ 6,77 m/s).
  - `moving_px 6.0`: chênh lệch trung vị giữa xe đỗ và xe chạy chỉ ≤ 1 px khi dữ liệu sạch.
  - `size_cv 0.05`: 38/41 track có giá trị 0, cao nhất tiếp theo 0,021, track 01/T3 là 0,111.
  - `yaw_jump_deg 120`: bắt được lật đầu 180°.
  - `v_max_car_ms 30`: tốc độ lớn nhất hợp lệ là 14,1 m/s, giá trị sai đầu tiên đã là 84,5 m/s.
  - `no_support_frames 3`.
- Bảng đúng/sai của bộ kiểm tra và phần tách calibration với đồng bộ: xem `ket-qua/check_report.md`. Trên sequence 01–04, cả 8 cờ đều đã được mở ảnh và cả 8 đều đúng (8/8):
  - `calib_step` 1/1
  - `moving_only` 1/1
  - `size_plausible` 1/1
  - `size_drift` 1/1
  - `implied_speed` 2/2
  - `no_support` 1/1
  - `yaw_flip` (ngoài 6 luật) 1/1

  Sequence 02 không có cờ nào và các số đo đều cách ngưỡng xa, nên nhóm không chỉnh ngưỡng vì nó.
- Tách calibration với đồng bộ (so xe đỗ với xe chạy trong cùng một ảnh):

  | Trường hợp | Xe đỗ | Xe chạy | Kết luận |
  | --- | --- | --- | --- |
  | Seq 01, cam03 frame 8 | T2 lệch khoảng 10–15 px | T10 lệch khoảng 10–15 px | Lệch bằng nhau, nhảy bậc từ frame 8 (frame 7 còn khít): **calibration (SNS)** |
  | Seq 05, cam01 frame 14 | T4 lệch 15 px | T9 lệch 14 px | Lệch bằng nhau, nhảy bậc từ frame 12: **calibration (SNS)** |
  | Seq 03, cam05 frame 2 | T5 lệch 2 px | T10 lệch 80 px | Chỉ xe chạy lệch: **đồng bộ (SNS)** |

- Quỹ lượt mở ảnh đã dùng: `18 / 30` lượt (chi tiết trong `ket-qua/audit_log.csv`).
  - Seq 01: 6
  - Seq 02: 0 (seq sạch)
  - Seq 03: 6
  - Seq 04: 2
  - Seq 05: 4

  Không sequence nào quá 6 lượt, không track nào quá 3 lượt.

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

Nhóm chạy `fusion_checks_l2.py` trên sequence 05 đúng một lần, với ngưỡng đã khóa, không sửa gì. Kết quả có 3 cờ, mở ảnh xác nhận cả 3 đều đúng (precision 3/3, dùng 4/6 lượt):

| Cờ | Đơn vị | Giá trị | Xác nhận trên ảnh | Mã |
| --- | --- | --- | --- | --- |
| `calib_step` | cam01, frame 12–19 | 0,75° (log 0,7°) | Ở frame 14, xe đỗ T4 lệch 15 px và xe chạy T9 lệch 14 px; ở frame 11 chỉ 3 px và 1 px. cam03 và cam05 lệch 0–5 px. | SNS |
| `implied_speed` | T3, frame 14–15 | 95 m/s | T3 nhảy x 18,9 → 13,6 m, sang một xe khác | LBL |
| `implied_speed` | T8, frame 14–15 | 91 m/s | T8 nhảy x 14,3 → 18,9 m, sang xe vàng của T3: tráo ID T3/T8 từ frame 15 | LBL |

Ngưỡng đặt từ sequence 01–04 bắt đúng cả hai loại lỗi trên dữ liệu mới, không có cờ sai. Giá trị 0,75° vượt tiêu chí 0,5° nhưng thấp hơn mức 1,10° ở seq 01, cho thấy `calib_deg` vẫn bắt được bước nhảy calibration nhỏ hơn.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Sequence | Đơn vị | Quyết định | Con số chính | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| 01 | cam03 từ frame 8 | Rework (SNS) | Bậc 1,10°; T2 và T10 cùng lệch khoảng 10–15 px | Hiệu chỉnh lại extrinsic cam03, chạy lại `calib_step` ra 0 cờ |
| 01 | Track T3, frame 10–19 (cam01, cam05) | Rework (LBL) | Chiều dài l từ 4,35 lên 5,44 m (+25%) khi xe đứng yên | Vẽ lại l ≈ 4,35 m, chạy lại `size_drift` ra 0 cờ |
| 02 | cam01, cam03, cam05 | Release | 0 cờ; residual xe đỗ và xe chạy chênh ≤ 1,5 px | Không cần |
| 03 | cam05 (đồng bộ) | Rework (SNS) | Xe chạy T10 lệch 80 px, xe đỗ T5 lệch 2 px | Đồng bộ lại timestamp, chạy lại `moving_only` ra 0 cờ |
| 03 | Track T2 frame 6–9; T4/T6 frame 12–19 | Rework (LBL) | Yaw lật 180°; tráo ID ở 84 m/s | Sửa yaw và đổi lại ID, chạy lại luật ra 0 cờ |
| 04 | Track T5 frame 0–19; T90 frame 4–11 | Rework (LBL/MDL) | l = 9,50 m (điểm LiDAR chỉ trải 4,77 m); T90 có 0 điểm LiDAR trong 8/8 frame | Vẽ lại T5, xóa T90, chạy lại luật ra 0 cờ |
| 05 | cam01 từ frame 12 | Rework (SNS) | 0,75°; T4 lệch 15 px, T9 lệch 14 px | Hiệu chỉnh lại extrinsic cam01, chạy lại `calib_step` ra 0 cờ |
| 05 | Track T3/T8, frame 15–19 | Rework (LBL) | 95 m/s và 91 m/s, tráo ID | Đổi lại ID, chạy lại `implied_speed` ra 0 cờ |

Tổng 15 dòng camera × sequence trong `qc6.csv`: 3 Release (toàn bộ seq 02) và 12 Rework, dòng Rework nào cũng có `condition`. Trong 12 dòng Rework:

- 3 dòng có nguyên nhân chính là lỗi cảm biến SNS: seq 01 cam03, seq 03 cam05, seq 05 cam01.
- 9 dòng còn lại là lỗi nhãn LBL.

Không có dòng Hold, vì mọi cờ đều đã được xác nhận bằng ảnh.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nhóm không làm phần cộng điểm Xưởng tính năng CVAT.
- Hạn chế đã ghi nhận:
  - Ở seq 01, lượt kiểm cam01 (T7, frame 8) không thấy được xe ở khoảng 36 m, nên kết luận "chỉ cam03 lệch" dựa trên việc chỉ cam03 có cờ và trên `calib_log.json` (chỉ cam03 đổi góc 0,9°), chứ không dựa trên ảnh cam01.
  - Ở seq 03, đoạn lệch đồng bộ của cam05 kéo dài quá frame 9 (T8 frame 12 vẫn lệch 74 px), nên điều kiện mở lại yêu cầu chạy lại `moving_only` trên cả frame 0–19.
