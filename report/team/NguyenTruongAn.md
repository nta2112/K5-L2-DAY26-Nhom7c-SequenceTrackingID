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
- Phase 2: merge cuboid thành Track và điền `gid` cho frame 0–4 trên task P2 (đã merge 18 Track; `gid` đang điền).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đã gán frame 0 trong khúc của mình. Buổi hiệu chỉnh chung frame 12 cùng nhóm chưa được ghi vào `QUYET_DINH.md` tại thời điểm viết bản nháp này.
- **Phase 1 (cuboid):** Hoàn thành 75 cuboid ở frame 0–4, gồm 52 Pedestrian, 20 Car và 3 Cyclist; số cuboid theo frame lần lượt là 14, 13, 15, 17, 16. Đã xuất `annotations.json` từ CVAT, lưu `nop_bai/p1/1.json` và bản gốc `nop_bai/p1/goc/1.json`.
- **Kiểm chéo & sửa lỗi:** Tự kiểm file Phase 1 trước khi nộp: mọi cuboid đều có đủ thuộc tính `occlusion`, `truncated`, `uncertain`, `gid` để trống đúng quy định Phase 1; kích thước các khối nằm trong vùng hợp lý theo guideline. Kiểm chéo chéo với thành viên STT 2 (Phong) sẽ thực hiện khi có file `2.json`.
- **Phase 2 (tracking & `gid`):** Đã merge các cuboid frame 0–4 thành 18 Track trên task P2 (17 Track bắt đầu ở frame 0, 1 Track bắt đầu ở frame 1), lưu `nop_bai/p2/1.json` và bản gốc `nop_bai/p2/goc/1.json`. Thuộc tính `gid` của 18 Track đang được điền và sẽ cấp số liên tiếp cho khúc 0–4, đồng bộ với người giữ sổ ID khi ghép Phase 2 của nhóm.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `TEAM.md` đã điền phân công; `QUYET_DINH.md`, `SO_ID.csv` đã được dựng từ mẫu nhưng chưa có dòng dữ liệu của STT 1; `KIEM_CHEO.md` đã có ghi nhận kiểm chéo từ các thành viên khác

## 5. Tự đánh giá và bài học rút ra

Phần Phase 1 của khúc 0–4 đã hoàn thành và tự kiểm đạt ở mức cấu trúc file và thuộc tính. Điểm cần rà soát thêm khi kiểm chéo: toàn bộ 75 cuboid đang để `occlusion = 0`, cần đối chiếu lại với ảnh camera và point cloud để bảo đảm các vật bị che một phần đã được đánh dấu đúng; một số Pedestrian có kích thước ngang tới khoảng 1,1 m nên cần kiểm tra lại khối ôm sát thân vật và balô/túi mang theo. Ở Phase 2 đã merge được 18 Track cho khúc 0–4; việc còn lại là điền `gid` cho từng Track, rà soát các Track có keyframe vượt khỏi khúc (ví dụ một Pedestrian tới frame 7) và xử lý các lỗi kiểm chéo ở frame gối 4 trước khi ghép Phase 2 của cả nhóm.
