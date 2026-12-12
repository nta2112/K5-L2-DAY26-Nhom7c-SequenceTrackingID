# Báo cáo cá nhân - Đinh Trường Phong

## 1. Thông tin thành viên

- Họ tên: Đinh Trường Phong
- MSSV: 2A202603126
- Email: dinhtruongphong2752004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4-9
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Phase 1: gán cuboid cho mọi vật trong frame 4-9 trên task P1, kể cả frame gối 4 (với STT 1) và 9 (với STT 3).
- Giữ guideline: theo dõi `GUIDELINE.md` và các quy ước nhóm đã chốt trong `QUYET_DINH.md`.
- Kiểm chéo: theo vòng tròn, STT 2 kiểm khúc của STT 3 (frame 9-15).
- Phase 2: merge cuboid thành Track, nhận `gid` của vật ở frame gối 4 từ STT 1, điền `gid` cho vật trong khúc 4-9 và đồng bộ `SO_ID.csv` với người giữ sổ ID.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia buổi hiệu chỉnh chung của nhóm, trong đó mỗi người gán độc lập frame 0 và 12 rồi đối chiếu số vật, lớp, kích thước và hướng trước khi chia khúc. `QUYET_DINH.md` hiện ghi nhận 2 quyết định về cấp `gid` ở Phase 2 và Truck frame 9-24 do STT 3 ghi lại.
- **Phase 1 (cuboid):** File `nop_bai/p1/2.json` (và bản gốc `nop_bai/p1/goc/2.json`) gồm 18 Track với 52 keyframe trong frame 4-9. Theo ghi nhận kiểm chéo của STT 4, file đang lưu ở chế độ Track thay vì Shape như quy định Phase 1 và cần chuyển đổi, đồng thời sửa các lệch hướng/kích thước so với STT 1 ở frame gối 4.
- **Kiểm chéo & sửa lỗi:** Khúc 4-9 của STT 2 đã được STT 4 (QC) kiểm và ghi vào `KIEM_CHEO.md` (chế độ Track thay vì Shape; ở frame gối 4 có vật lệch hướng và kích thước so với STT 1) với trạng thái chưa sửa tại thời điểm cập nhật báo cáo này. Phần STT 2 kiểm khúc của STT 3 chưa có dòng ghi nhận riêng trong `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** File `nop_bai/p2/2.json` (và bản gốc `nop_bai/p2/goc/2.json`) gồm 15 Track trong khúc 4-9 đã điền `gid` ở bản hiện tại (các số 1, 2, 3, 5, 6, 7, 9, 10, 11, 13, 14, 15, 16, 18, 19), trong đó `gid` 19 là số phát sinh mới của khúc này. Còn 3 Pedestrian ở frame 5-9 trong file P2 đang ở dạng Shape rời, chưa merge thành Track và chưa có `gid`; ghép thử `--track` đối ứng chúng với `gid` 21, 22, 23 ở phía STT 3 tại frame 9.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

Khúc 4-9 nằm giữa hai frame gối 4 và 9 nên dễ phát sinh lệch hướng, lệch kích thước và lệch `gid` so với hai người kề bên. Bài học rút ra là phải chuyển file Phase 1 về đúng chế độ Shape, rà lại các vật ở frame gối ngay sau khi gán xong và điền `gid` cả cho các Shape chỉ xuất hiện trong một frame của khúc mình, thay vì chỉ điền cho Track.
