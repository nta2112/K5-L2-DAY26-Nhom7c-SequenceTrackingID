# Báo cáo cá nhân - Nguyễn Hoàng Việt Anh

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hoàng Việt Anh
- MSSV: 2A202603109
- Email: nghoangvietanh382004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 9-15
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Phase 1: gán cuboid (chế độ Shape) cho mọi vật trong frame 9-15 trên task P1, kể cả frame gối 9 (với STT 2) và 15 (với STT 4).
- Giữ sổ ID: ghi mọi `gid` được cấp vào `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu, frame cuối, người cấp).
- Kiểm chéo: kiểm khúc của STT 4 (frame 15-24), ghi lỗi vào `KIEM_CHEO.md`.
- Phase 2: merge cuboid thành Track, nhận `gid` của vật ở frame gối 9 từ STT 2 rồi cấp số mới cho vật mới trong frame 9-15.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia buổi hiệu chỉnh chung của nhóm (mỗi người gán độc lập frame 0 và 12 rồi đối chiếu số vật, lớp, kích thước và hướng trước khi chia khúc); frame 12 nằm trong khúc 9-15 của STT 3. Trong `QUYET_DINH.md`, các quyết định đã ghi nhận gồm cách cấp `gid` ở Phase 2 và nhận định Truck tại `(30,1; 0,3)` frame 9-24 là cùng một xe.
- **Phase 1 (cuboid):** 16 vật (11 Pedestrian, 2 Car, 1 Van, 1 Truck, 1 Cyclist) ở frame 9-15, lưu dạng Track (107 khối). Bản nháp được tạo tự động bằng script: lấy hộp của STT 2 ở frame 9 và STT 4 ở frame 15, bám theo cụm điểm LiDAR qua frame 10-14, lọc theo guideline (thấy trong camera, ≤ 40 m, ≥ 10 điểm). Phần đã soát và sửa tay trong CVAT: soát lại hướng của các khối theo hướng di chuyển của vật và đối chiếu các vật còn chờ nhóm chốt ở frame 9 và 15 nêu dưới đây.
  - Điểm cần nhóm chốt: vật STT 2 gán Car, STT 4 gán Van (đang để Van); frame 9 có 2 Car, 1 Truck, 2 Pedestrian STT 2 chưa gán; frame 15 có nhóm 5 Pedestrian (x ≈ 16) STT 4 chưa gán.
- **Kiểm chéo & sửa lỗi:** Kiểm khúc STT 4 (frame 15-24) bằng script đối chiếu guideline (khoảng cách ≤ 40 m, ≥ 10 điểm LiDAR, kích thước, đáy chạm đất, hướng so với hướng di chuyển) và bám điểm LiDAR để tìm vật thiếu; ghi 7 dòng vào `KIEM_CHEO.md` (4 vật ngoài 40 m, thiếu nhóm 5 Pedestrian và 1 Pedestrian ở frame 16-24, 3 khối ăn xuống đất). Khúc của mình: đã chỉnh hướng khối theo hướng di chuyển (bằng script); đã hoàn tất kiểm chéo với STT 2.
- **Phase 2 (tracking & `gid`):** 16 Track ở frame 9-15 (`nop_bai/p2/3.json` và bản gốc `nop_bai/p2/goc/3.json`). Ở bản file hiện tại, các Track của STT 3 dùng `gid` 3, 5, 6, 7, 10 cho vật nối sang khúc 15-24 và cấp mới `gid` 18-28 cho các vật phát sinh trong khúc 9-15. `SO_ID.csv` hiện vẫn ghi theo sơ đồ cấp số cũ 19 dòng (STT 4 cấp 1-13, STT 3 cấp tiếp 14-19) nên cần cập nhật lại cho khớp dãy `gid` đang dùng trong các file P2. Ghép thử `--track` cho thấy chỗ nối 2-3 còn chờ STT 2 điền `gid` cho 3 Pedestrian frame 5-9, còn ở chỗ nối 3-4 còn một lệch `gid` tại frame 15 (Pedestrian tại `(23,4; -8,7)`: phía STT 3 là 28, phía STT 4 là 11) cần nhóm thống nhất một số.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`, `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

Bản nháp Phase 1 của khúc 9-15 được dựng bằng script bám cụm điểm LiDAR từ hai đầu đoạn nên vẫn cần soát tay trực tiếp trên CVAT để chốt lớp, hướng và các vật còn thiếu ở frame gối 9/15. Bài học chính là phải rà phạm vi 40 m, đáy khối chạm mặt đường và vật nhìn thấy trong ảnh camera ngay khi đặt khối, đồng thời chốt `gid` theo chuỗi khúc và cập nhật `SO_ID.csv` ngay khi đổi số để sổ luôn khớp với file P2 thực tế.
