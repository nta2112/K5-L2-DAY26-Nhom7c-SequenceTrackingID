# Báo cáo nhóm - Day 26

> **Trạng thái cập nhật:** Repo đã có đủ file Phase 1 và Phase 2 của cả 4 thành viên (kèm bản gốc `goc/`). Đã chạy thử ghép bằng `tools/ghep.py`: Phase 1 còn 57 dòng bất đồng; Phase 2 giảm từ 95 dòng (khi An và Phong chưa điền `gid`) xuống 58 dòng sau khi điền/đồng bộ `gid` trong các file `nop_bai/p2/*.json` hiện tại (32 `gid` duy nhất). Vẫn còn xung đột `gid` cụ thể ở các frame gối (xem mục 3) và `SO_ID.csv` đang theo sơ đồ cấp số cũ 19 dòng, chưa khớp với dãy `gid` 1-32 hiện tại - cần người giữ sổ ID cập nhật lại trước khi chốt `nhom.json` của cả hai phase.

## 1. Thông tin nhóm

- Tên nhóm: Nhom7c
- Số thành viên: 4 (Lớp/Level: L2, Repo: `K5-L2-DAY26-Nhom7c-SequenceTrackingID`)
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm 4 người phân công vai trò và chia khúc frame theo đúng [PHOI_HOP.md](../../PHOI_HOP.md) (gối 1 frame giữa hai khúc kề nhau):
  - STT 1 - Nguyễn Trường An (frame 0-4): Trưởng nhóm (quản lý repo, ghép tệp, tự kiểm).
  - STT 2 - Đinh Trường Phong, MSSV `2A202603126` (frame 4-9): Giữ guideline (`QUYET_DINH.md`).
  - STT 3 - Việt Anh (frame 9-15): Giữ sổ ID (`SO_ID.csv`).
  - STT 4 - Trương Duy Anh, MSSV `2A202603027` (frame 15-24): QC kiêm viết báo cáo nhóm và kiểm hướng/kích thước (`KIEM_CHEO.md`, `report/team/group_report.md`).
- Tiến độ hiện tại:
  - Phase 1: đã có đủ 4 file - `1.json` (75 cuboid Shape, F0-4 của An), `2.json` (18 Track/52 keyframe, F4-9 của Phong), `3.json` (16 Track/123 keyframe, F9-15 của Việt Anh) và `4.json` (87 cuboid Shape, F15-24: 51 Pedestrian, 18 Car, 10 Truck, 8 Van của Duy Anh). File của Phong và Việt Anh đang ở dạng Track thay vì Shape và còn nhiều bất đồng ở frame gối; chưa sửa vào các file `nop_bai/p1/*.json` trong repo.
  - Phase 2: đã có đủ 4 file - An 18 Track (`gid` 1-18), Phong 15 Track + các Shape 1-frame trong khúc 4-9, Việt Anh 16 Track, Duy Anh 12 Track + 1 Shape. `gid` đã điền cho mọi Track trong khúc của từng người, trừ 3 Pedestrian ở frame 5-9 trong file của Phong còn để dạng Shape chưa có `gid`; các `gid` mới phát sinh ở khúc sau gồm 19 (Phong), 20-28 (Việt Anh) và 29-32 (Duy Anh).

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu từ `tools/ghep.py` chạy với đủ 4 tệp của nhóm (Phase 1 không có `--track`; Phase 2 có `--track`):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 57 | 57 (chưa sửa các file `nop_bai/p1/*.json`) | Hướng lệch quá 15° (19 dòng), chỉ người 2 gán (11), chỉ người 3 gán (9), kích thước lệch quá 15% (13); còn 1 ca khác lớp Car/Van ở frame 9 tại `(33,2; 3,5)` |
| Phase 2 (`khac_biet_p2.csv`) | 95 | 58 (sau khi điền/đồng bộ `gid` vào các file `nop_bai/p2/*.json` hiện tại; bản `goc/` giữ nguyên) | Thiếu `gid` (15 dòng, thuộc 3 Pedestrian frame 5-9 của Phong), hướng lệch quá 15° (13), chỉ người 3 gán (9), chỉ người 2 gán (7); còn 3 chỗ lệch `gid` ở frame gối: frame 4 (`gid` 12 và 17 chỉ có ở phía An), frame 9 (`gid` 9 Car của Phong ↔ `gid` 20 Van của Việt Anh tại `(33,2; 3,5)`, và 3 Pedestrian chưa `gid` ở phía Phong ↔ `gid` 21-23 ở phía Việt Anh), frame 15 (`gid` 28 của Việt Anh ↔ `gid` 11 của Duy Anh tại `(23,4; -8,7)`) |

## 4. Ba ca khó nhất

1. **Vật ở ranh giới phạm vi 40 m, vùng nhìn camera và sót vật ở frame gối (frame 0-9 & 15-24):** Một số khối Car/Pedestrian ở khoảng cách 40,3-48,8 m hoặc có `x < 0` ở `1.json`-`2.json` cần đối chiếu chặt giữa point cloud và ảnh camera để loại bỏ khối ngoài vùng gán theo `GUIDELINE.md`; đồng thời ở frame gối 4 có 4 vật phía trước xe (~26-35 m) chỉ có ở `2.json`. Ở khúc 15-24, xe đạp dựng cạnh gốc cây bên vỉa hè phải dễ gây nhầm với `Cyclist` nhưng đã được loại đúng theo guideline (không có người ngồi).
2. **Độ trôi cao độ `z`, kích thước vật chỉ thấy một phần và ổn định giữa các thành viên (frame 1-24):** Ở `1.json` có khối Car bị nhấc khỏi mặt đường (`z = +1,81 m` tại F3); ở frame gối 4 có 10/14 vật khớp lệch kích thước > 15%. Ở khúc 15-24, mặt đường trong hệ tọa độ cố định dốc/trôi `z` từ `-1,04 m` (F15) lên `+0,49 m` (F24), đòi hỏi căn đáy khối theo cao độ mặt đường từng frame; riêng xe buýt thành phố di chuyển cùng chiều (`Truck`, ~22-24 m) chỉ có đám điểm mặt sau nên cần giữ kích thước thật ổn định (`10,5 × 2,55 × 2,95 m`) xuyên suốt 10 frame.
3. **Che khuất hoàn toàn rồi hiện lại, hướng mũi khối (`yaw`) và thuộc tính `occlusion`:** Giữa `1.json` và `2.json` ở frame 4 có 6 vật bị đảo hướng ngược chiều (`143,6°-168,5°`), và cả hai tệp đều để `occlusion = 0` cho toàn bộ khối. Ở khúc 15-24, xe Mercedes SLK đỗ bên trái bị xe Van VW T4 đi ngược chiều che khuất hoàn toàn từ F17-F20 rồi hiện lại ở F21-F24 - cần giữ nguyên một Track/một `gid` và bật cờ `occluded = true` ở các frame bị che kín thay vì tách ID.

## 5. Tổng hợp đóng góp

- **STT 1 - Nguyễn Trường An (Trưởng nhóm):** Quản lý repo và bộ sổ ở thư mục gốc; Phase 1: 75 cuboid Shape frame 0-4; Phase 2: 18 Track frame 0-4 đã điền `gid`; chạy ghép thử hai phase và tự kiểm bằng `tools/kiem_tra.py`.
- **STT 2 - Đinh Trường Phong (Giữ guideline):** Phase 1: 18 Track frame 4-9; Phase 2: 15 Track frame 4-9. Còn thiếu báo cáo cá nhân và `gid` cho 3 Pedestrian frame 5-9 trong file P2 của mình.
- **STT 3 - Nguyễn Hoàng Việt Anh (Giữ sổ ID):** Phase 1: 16 Track frame 9-15; Phase 2: 16 Track frame 9-15 đã điền `gid`; lập [SO_ID.csv](../../SO_ID.csv) và 2 dòng quyết định trong [QUYET_DINH.md](../../QUYET_DINH.md); kiểm chéo khúc của STT 4 (7 dòng trong [KIEM_CHEO.md](../../KIEM_CHEO.md)).
- **STT 4 - Trương Duy Anh (QC kiêm viết báo cáo):** Phase 1: 87 cuboid Shape frame 15-24; Phase 2: 12 Track + 1 Shape frame 15-24 đã điền `gid`; kiểm chéo khúc của STT 1 và STT 2 cùng các frame gối trong [KIEM_CHEO.md](../../KIEM_CHEO.md); soạn báo cáo nhóm này và báo cáo cá nhân.

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung bước tự kiểm tra nhanh tọa độ/kích thước/cao độ `z` theo mặt đường từng frame và khoảng cách ≤ 40 m trước khi nộp `nop_bai/p1/<số>.json` để tránh lỗi khối lơ lửng, lún đất hoặc ngoài vùng gán.
- Thống nhất rõ quy ước phân lớp cho xe buýt thành phố (`Truck`) và cách xử lý vật bị che kín nhiều frame liên tiếp ngay từ bước hiệu chỉnh frame 0 và 12.
- Nhắc thành viên cập nhật thuộc tính `occlusion` (`0/1/2`) và `truncated` (`có/không`) ngay khi đặt khối ở Phase 1 thay vì để mặc định.
