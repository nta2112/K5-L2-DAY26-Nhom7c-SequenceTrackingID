# Báo cáo cá nhân — Nguyen Truong An

> Bản nháp: tên file sẽ được đổi thành dạng `<MSSV>_NguyenTruongAn.md` khi bổ sung MSSV.

## 1. Thông tin thành viên

- Họ tên: Nguyen Truong An
- MSSV: Chưa bổ sung
- Email: Chưa bổ sung
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Phase 1: gán cuboid (chế độ Shape) cho mọi vật trong frame 0–4 trên task P1.
- Trưởng nhóm: điền TEAM.md, dựng bộ sổ ở thư mục gốc, chạy ghép Phase 1 và Phase 2 khi đủ file của cả nhóm, chạy tự kiểm và push các mốc nộp.
- Phase 2: merge cuboid thành Track và điền `gid` cho frame 0–4 trên task P2 (đã merge 18 Track và điền đủ `gid` 1–18 ở bản hiện tại).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đã gán frame 0 trong khúc của mình. Buổi hiệu chỉnh chung frame 12 cùng nhóm chưa được ghi vào `QUYET_DINH.md` tại thời điểm viết bản nháp này.
- **Phase 1 (cuboid):** Hoàn thành 75 cuboid ở frame 0–4, gồm 52 Pedestrian, 20 Car và 3 Cyclist; số cuboid theo frame lần lượt là 14, 13, 15, 17, 16. Đã xuất `annotations.json` từ CVAT, lưu `nop_bai/p1/1.json` và bản gốc `nop_bai/p1/goc/1.json`.
- **Kiểm chéo & sửa lỗi:** Duy Anh (QC) đã kiểm khúc 0–4 của An và ghi các lỗi vào `KIEM_CHEO.md`, gồm: Car tại `(-38,2; 30,3)` cách ~48,8 m và Car ở frame 0–1 cách 40,3–41,3 m (vượt ngưỡng 40 m), một số khối có `x < 0`, cao độ `z` trôi ở vài frame, `yaw` của Cyclist đảo giữa frame 2–3, một Pedestrian có ở frame 0–3 nhưng chưa thấy ở frame 4, và toàn bộ 75 khối đang để `occlusion = 0`. Các lỗi này vẫn đang ở trạng thái “Chưa” sửa trong biên bản tại thời điểm cập nhật báo cáo này.
- **Phase 2 (tracking & `gid`):** Đã merge các cuboid frame 0–4 thành 18 Track trên task P2 (17 Track bắt đầu ở frame 0, 1 Track bắt đầu ở frame 1) và điền đủ `gid` 1–18 cho 18 Track ở bản `nop_bai/p2/1.json` hiện tại; bản gốc `nop_bai/p2/goc/1.json` giữ nguyên trước đồng bộ. Chạy thử `tools/ghep.py --track` cho thấy ở frame gối 4 còn 2 vật chỉ có ở phía An (`gid` 12 Pedestrian tại `(-9,9; 21,2)` và `gid` 17 Car tại `(-38,2; 30,4)`) chưa có đối ứng ở phía Phong, cần chốt cùng Phong sau khi rà lại phạm vi 40 m và vùng nhìn camera.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `TEAM.md` đã điền phân công nhưng MSSV/email của An chưa bổ sung; `QUYET_DINH.md` đã có 2 dòng quyết định cấp `gid`; `SO_ID.csv` hiện có 19 dòng theo sơ đồ cấp số cũ và **chưa khớp** với dãy `gid` 1–32 đang dùng trong các file `nop_bai/p2/*.json` hiện tại, cần người giữ sổ ID cập nhật lại; `KIEM_CHEO.md` đã có ghi nhận kiểm chéo từ các thành viên khác

## 5. Tự đánh giá và bài học rút ra

Phần Phase 1 của khúc 0–4 đã hoàn thành và tự kiểm đạt ở mức cấu trúc file và thuộc tính. Điểm cần rà soát thêm khi kiểm chéo: toàn bộ 75 cuboid đang để `occlusion = 0`, cần đối chiếu lại với ảnh camera và point cloud để bảo đảm các vật bị che một phần đã được đánh dấu đúng; một số Pedestrian có kích thước ngang tới khoảng 1,1 m nên cần kiểm tra lại khối ôm sát thân vật và balô/túi mang theo. Ở Phase 2 đã merge và điền đủ `gid` cho 18 Track của khúc 0–4; việc còn lại là chốt với Phong về 2 vật ở frame gối 4 chưa có đối ứng (`gid` 12 và 17), rà soát Track có keyframe vượt khỏi khúc (ví dụ một Pedestrian tới frame 7), cập nhật `SO_ID.csv` theo dãy `gid` hiện tại và xử lý các lỗi kiểm chéo trước khi ghép Phase 2 của cả nhóm.
