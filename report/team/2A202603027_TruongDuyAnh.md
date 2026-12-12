# Báo cáo cá nhân — Trương Duy Anh (2A202603027)

## 1. Thông tin thành viên

- Họ tên: Trương Duy Anh
- MSSV: 2A202603027
- Email: `duyanh211105@gmail.com`
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC (kiêm viết báo cáo nhóm và kiểm hướng/kích thước theo phân công nhóm 4 người)

## 2. Phần việc phụ trách

- **Phase 1 (cuboid, frame 15–24):** Gán cuboid chế độ Shape trên CVAT 2.81.0 cho toàn bộ vật đủ điều kiện (nhìn thấy trong ảnh camera, ≤ 40 m, ≥ 10 điểm LiDAR) ở frame 15–24 (kể cả frame gối 15 với Việt Anh), xuất `nop_bai/p1/4.json` và bản gốc `nop_bai/p1/goc/4.json`.
- **QC & kiểm hướng/kích thước:** Kiểm chéo vòng tròn khúc của người 1 (Nguyễn Trường An, frame 0–4) và rà soát sai lệch kích thước (> 15%), hướng (> 15°), cao độ và phạm vi gán; ghi nhận chi tiết vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`, frame 15–24):** Sau khi nhóm ghép `nhom_p1.zip`, tạo task `P2`, gộp cuboid thành Track (giữ nguyên `CUBOID SHAPE` và điền `gid` cho vật chỉ xuất hiện 1 frame), nhận `gid` từ frame gối 15 của Việt Anh rồi cấp `gid` mới theo `SO_ID.csv`, xuất `nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json`.
- **Viết báo cáo nhóm:** Tổng hợp `report/team/group_report.md` sau khi cả nhóm hoàn tất ghép Phase 1 và Phase 2 (kèm số liệu bất đồng từ `khac_biet_p1.csv` và `khac_biet_p2.csv`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu tiêu chuẩn gán nhãn của nhóm theo `GUIDELINE.md` (5 lớp, phạm vi ≤ 40 m, ≥ 10 điểm LiDAR, nhìn thấy trong ảnh camera, đáy chạm mặt đường). Các quyết định chốt chung của nhóm sẽ được đồng bộ trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Chờ hoàn tất gán tay trực tiếp trên CVAT 2.81.0 cho khúc frame 15–24 để xuất `nop_bai/p1/4.json` và `nop_bai/p1/goc/4.json` (tuân thủ `RULES.md`, không dùng auto-annotation hay nhãn bên ngoài).
- **Kiểm chéo & sửa lỗi:** Đã thực hiện kiểm chéo Phase 1 cho khúc của người 1 (`nop_bai/p1/1.json`, frame 0–4, tổng 75 cuboid) và ghi nhận 10 nhóm vấn đề cụ thể vào `KIEM_CHEO.md` (các khối vượt ngưỡng 40 m, khối Car lơ lửng tại `z = +1,81 m` ở frame 3, Cyclist đảo hướng gần 180° giữa frame 2 và 3, kiểm tra các khối `x < 0` so với ảnh camera, kích thước Pedestrian/Car, nghiêng `ry`, sót vật ở frame gối 4, và toàn bộ khối đang để `occlusion = 0`). Phần kiểm tra bất đồng ở frame gối 15 với người 3 (Việt Anh) sẽ thực hiện ngay khi có `3.json` và `4.json`.
- **Phase 2 (tracking & `gid`):** Chưa thực hiện; phụ thuộc vào bản ghép Phase 1 (`nhom_p1.zip`) của cả 4 thành viên.

## 4. Bằng chứng

- Thông tin thành viên & phân công: `TEAM.md` (STT 4, MSSV `2A202603027`, frame 15–24)
- Biên bản kiểm chéo QC: `KIEM_CHEO.md` (10 mục kiểm chéo Phase 1: `4 (Duy Anh) → 1 (An)`)
- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json` (bổ sung sau khi xuất từ CVAT)
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json` (bổ sung sau khi xuất từ CVAT và sửa theo kiểm chéo)
- Báo cáo nhóm (vai trò kiêm nhiệm): `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Qua bước kiểm chéo `nop_bai/p1/1.json`, nhận thấy các lỗi dễ gặp nhất khi gán cuboid 3D là: đặt khối ngoài phạm vi 40 m hoặc ngoài vùng nhìn của ảnh camera, không kiểm tra đủ 3 hình chiếu dẫn đến khối bị nhấc khỏi mặt đường (`z` lệch mạnh) hoặc đảo ngược hướng mũi khối giữa các frame liên tiếp, và quên cập nhật thuộc tính `occlusion` khi vật bị che khuất.
- Khi tự gán khúc frame 15–24 trên CVAT, cần kiểm tra kỹ 3 hình chiếu (Top/Side/Front) song song ảnh camera cho từng khối, đặc biệt giữ nhất quán kích thước và hướng tại frame gối 15 để giảm tối đa bất đồng khi ghép với người 3.
