# Báo cáo cá nhân — Nguyễn Hoàng Việt Anh

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hoàng Việt Anh
- MSSV: 2A202603109
- Email: nghoangvietanh382004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Phase 1: gán cuboid (chế độ Shape) cho mọi vật trong frame 9–15 trên task P1, kể cả frame gối 9 (với STT 2) và 15 (với STT 4).
- Giữ sổ ID: ghi mọi `gid` được cấp vào `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu, frame cuối, người cấp).
- Kiểm chéo: kiểm khúc của STT 4 (frame 15–24), ghi lỗi vào `KIEM_CHEO.md`.
- Phase 2: merge cuboid thành Track, nhận `gid` của vật ở frame gối 9 từ STT 2 rồi cấp số mới cho vật mới trong frame 9–15.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** ...
- **Phase 1 (cuboid):** 16 vật (13 Pedestrian, 2 Car, 1 Van, 1 Truck, 1 Cyclist) ở frame 9–15, lưu dạng Track (107 khối). Bản nháp được tạo tự động bằng script: lấy hộp của STT 2 ở frame 9 và STT 4 ở frame 15, bám theo cụm điểm LiDAR qua frame 10–14, lọc theo guideline (thấy trong camera, ≤ 40 m, ≥ 10 điểm). Phần đã soát và sửa tay trong CVAT: ...
  - Điểm cần nhóm chốt: vật STT 2 gán Car, STT 4 gán Van (đang để Van); frame 9 có 2 Car, 1 Truck, 2 Pedestrian STT 2 chưa gán; frame 15 có nhóm 5 Pedestrian (x ≈ 16) STT 4 chưa gán.
- **Kiểm chéo & sửa lỗi:** Kiểm khúc STT 4 (frame 15–24) bằng script đối chiếu guideline (khoảng cách ≤ 40 m, ≥ 10 điểm LiDAR, kích thước, đáy chạm đất, hướng so với hướng di chuyển) và bám điểm LiDAR để tìm vật thiếu; ghi 7 dòng vào `KIEM_CHEO.md` (4 vật ngoài 40 m, thiếu nhóm 5 Pedestrian và 1 Pedestrian ở frame 16–24, 3 khối ăn xuống đất). Khúc của mình: đã chỉnh hướng khối theo hướng di chuyển (bằng script); chờ STT 2 kiểm chéo.
- **Phase 2 (tracking & `gid`):** 16 Track ở frame 9–15 (`nop_bai/p2/3.json`). Vật có ở frame gối 15 nhận `gid` của STT 4: Car 1, 2; Van 4; Truck 5 (cùng xe với Truck của STT 4, nối liền 38,8 → 40,8 m); Pedestrian 6–11. Cấp mới `gid` 14–18 cho nhóm 5 Pedestrian ở `x ≈ 14–17` và 19 cho Cyclist (frame 9–12). Ghi đủ `gid` 1–19 vào `SO_ID.csv` và chốt cách đánh số trong `QUYET_DINH.md`. Ghép thử với `--track`: chỗ nối 3–4 không còn lỗi `gid`; chỗ nối 2–3 chờ STT 2 điền `gid` cho frame 9.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`, `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

...
