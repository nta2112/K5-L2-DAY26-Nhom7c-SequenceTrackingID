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
- Phase 2: merge cuboid thành Track và điền `gid` cho frame 0–4 trên task P2 (chưa thực hiện, chờ bản ghép Phase 1 của nhóm).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đã gán frame 0 trong khúc của mình. Buổi hiệu chỉnh chung frame 12 cùng nhóm chưa được ghi vào `QUYET_DINH.md` tại thời điểm viết bản nháp này.
- **Phase 1 (cuboid):** Hoàn thành 75 cuboid ở frame 0–4, gồm 52 Pedestrian, 20 Car và 3 Cyclist; số cuboid theo frame lần lượt là 14, 13, 15, 17, 16. Đã xuất `annotations.json` từ CVAT, lưu `nop_bai/p1/1.json` và bản gốc `nop_bai/p1/goc/1.json`.
- **Kiểm chéo & sửa lỗi:** Tự kiểm file Phase 1 trước khi nộp: mọi cuboid đều có đủ thuộc tính `occlusion`, `truncated`, `uncertain`, `gid` để trống đúng quy định Phase 1; kích thước các khối nằm trong vùng hợp lý theo guideline. Kiểm chéo chéo với thành viên STT 2 (Phong) sẽ thực hiện khi có file `2.json`.
- **Phase 2 (tracking & `gid`):** Chưa thực hiện. Phụ thuộc vào file `nhom_p1.zip` sau khi ghép Phase 1 của cả nhóm; khi đó sẽ merge Track và cấp `gid` đầu tiên cho khúc 0–4.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json` (Phase 2 chưa có)
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json` (Phase 2 chưa có)
- Ghi nhận khác: `TEAM.md` đã điền phân công; `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` đã được dựng từ mẫu nhưng chưa có dòng dữ liệu

## 5. Tự đánh giá và bài học rút ra

Phần Phase 1 của khúc 0–4 đã hoàn thành và tự kiểm đạt ở mức cấu trúc file và thuộc tính. Điểm cần rà soát thêm khi kiểm chéo: toàn bộ 75 cuboid đang để `occlusion = 0`, cần đối chiếu lại với ảnh camera và point cloud để bảo đảm các vật bị che một phần đã được đánh dấu đúng; một số Pedestrian có kích thước ngang tới khoảng 1,1 m nên cần kiểm tra lại khối ôm sát thân vật và balô/túi mang theo. Phần tracking Phase 2 và ghép nhóm ở vai trò trưởng nhóm sẽ hoàn thành sau khi các thành viên nộp đủ file ở khúc của mình.
