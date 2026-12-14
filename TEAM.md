# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom88
- Lớp / Level: K5 · L2
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2-DAY27-Nhom88-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Lê Đức Thanh | 2A202603328 | leducthanh26012003@gmail.com | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) · chủ seq 05 |
|   2 | Nguyễn Việt Minh | 2A202604043 | nvm23012003@gmail.com | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) · chủ seq 04, 5 slide |
|   3 | Phạm Trần Anh | 2A202604057 | trananhpham512@gmail.com | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) · chủ seq 02 |
|   4 | Phạm Quang Huy | 2A202604055 | huyde1357@gmail.com | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) · chủ seq 03 |
|   5 | Cao Văn Dương | 2A202604056 | duong.cv.hec@gmail.com | P5      | Điều phối (giữ giờ, gắn tag, `group_report.md`) · chủ seq 01 |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: track 1 (Car, x ≈ 9,9 m, y ≈ −5,9 m; tốc độ 0,0 m/s): điểm LiDAR, ảnh camera và cuboid khớp, không thấy lệch.
- Xe chạy track: track 7 (Car, x ≈ 25,5 m, y ≈ −1,8 m; tốc độ ≈ 13,1 m/s): điểm LiDAR, ảnh camera và cuboid khớp, không thấy lệch.
- Nhân chứng đang bất đồng (nếu có): không có ở frame 0. Xe đỗ và xe chạy đều khớp, nên tại frame 0 chưa có dấu hiệu lỗi calibration hay lệch đồng bộ.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
