# Báo cáo nhóm — Day 26

> **Trạng thái cập nhật (do Trương Duy Anh — vai trò QC kiêm viết báo cáo — tổng hợp):** Hiện repo đã có Phase 1 của STT 1 (`1.json`), STT 2 (`2.json`) và trọn bộ Phase 1 & Phase 2 khúc 15–24 của STT 4 (`nop_bai/p1/4.json`, `nop_bai/p2/4.json` cùng bản gốc `goc/`). Đang chờ STT 3 (`3.json`, frame 9–15) và các tệp Phase 2 còn lại (`1.json`–`3.json`) để chạy `tools/ghep.py`, đồng bộ `SO_ID.csv` và chốt số liệu ghép cuối cùng từ `khac_biet_p1.csv` và `khac_biet_p2.csv`.

## 1. Thông tin nhóm

- Tên nhóm: Nhom7c
- Số thành viên: 4 (Lớp/Level: L2, Repo: `K5-L2-DAY26-Nhom7c-SequenceTrackingID`)
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm 4 người phân công vai trò và chia khúc frame theo đúng [PHOI_HOP.md](../../PHOI_HOP.md) (gối 1 frame giữa hai khúc kề nhau):
  - STT 1 — Nguyễn Trường An (frame 0–4): Trưởng nhóm (quản lý repo, ghép tệp, tự kiểm).
  - STT 2 — Đinh Trường Phong, MSSV `2A202603126` (frame 4–9): Giữ guideline (`QUYET_DINH.md`).
  - STT 3 — Việt Anh (frame 9–15): Giữ sổ ID (`SO_ID.csv`).
  - STT 4 — Trương Duy Anh, MSSV `2A202603027` (frame 15–24): QC kiêm viết báo cáo nhóm và kiểm hướng/kích thước (`KIEM_CHEO.md`, `report/team/group_report.md`).
- Tiến độ hiện tại:
  - Phase 1: đã có `1.json` (75 cuboid, F0–4), `2.json` (18 track/34 keyframe, F4–9 — đang cần chuyển về Shape và sửa theo kiểm chéo), `4.json` (87 cuboid Shape, F15–24: 51 Pedestrian, 18 Car, 10 Truck, 8 Van). Chờ `3.json` (F9–15) để ghép `nhom_p1.json`.
  - Phase 2: đã có `4.json` (12 Track + 1 Shape 1-frame = 13 vật thể, 92 khung–khối, đã xử lý `occluded` và `outside`). Chờ `1.json`–`3.json` và `SO_ID.csv` để đồng bộ `gid` qua các frame gối 4, 9, 15 và ghép `nhom_p2.json`.

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu chính thức từ `khac_biet_p1.csv` và `khac_biet_p2.csv` sẽ được điền sau khi trưởng nhóm chạy `tools/ghep.py` với đủ 4 tệp của nhóm:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | Chờ ghép đủ 4 tệp | Chờ xử lý | Kiểm chéo sơ bộ `1.json`, `2.json` và frame gối 4 ghi nhận 14 mục trong `KIEM_CHEO.md`: lệch kích thước > 15% ở 10/14 vật khớp, đảo hướng `yaw` ~144°–168,5° ở 6 vật, thiếu/thừa 6 vật ở frame 4, và `2.json` gán bằng chế độ Track |
| Phase 2 (`khac_biet_p2.csv`) | Chờ ghép đủ 4 tệp | Chờ xử lý | Cần đồng bộ `gid` giữa các khúc qua frame gối 4, 9, 15 theo `SO_ID.csv` và kiểm tra nhất quán cờ `occluded` / `outside` |

## 4. Ba ca khó nhất

1. **Vật ở ranh giới phạm vi 40 m, vùng nhìn camera và sót vật ở frame gối (frame 0–9 & 15–24):** Một số khối Car/Pedestrian ở khoảng cách 40,3–48,8 m hoặc có `x < 0` ở `1.json`–`2.json` cần đối chiếu chặt giữa point cloud và ảnh camera để loại bỏ khối ngoài vùng gán theo `GUIDELINE.md`; đồng thời ở frame gối 4 có 4 vật phía trước xe (~26–35 m) chỉ có ở `2.json`. Ở khúc 15–24, xe đạp dựng cạnh gốc cây bên vỉa hè phải dễ gây nhầm với `Cyclist` nhưng đã được loại đúng theo guideline (không có người ngồi).
2. **Độ trôi cao độ `z`, kích thước vật chỉ thấy một phần và ổn định giữa các thành viên (frame 1–24):** Ở `1.json` có khối Car bị nhấc khỏi mặt đường (`z = +1,81 m` tại F3); ở frame gối 4 có 10/14 vật khớp lệch kích thước > 15%. Ở khúc 15–24, mặt đường trong hệ tọa độ cố định dốc/trôi `z` từ `-1,04 m` (F15) lên `+0,49 m` (F24), đòi hỏi căn đáy khối theo cao độ mặt đường từng frame; riêng xe buýt thành phố di chuyển cùng chiều (`Truck`, ~22–24 m) chỉ có đám điểm mặt sau nên cần giữ kích thước thật ổn định (`10,5 × 2,55 × 2,95 m`) xuyên suốt 10 frame.
3. **Che khuất hoàn toàn rồi hiện lại, hướng mũi khối (`yaw`) và thuộc tính `occlusion`:** Giữa `1.json` và `2.json` ở frame 4 có 6 vật bị đảo hướng ngược chiều (`143,6°–168,5°`), và cả hai tệp đều để `occlusion = 0` cho toàn bộ khối. Ở khúc 15–24, xe Mercedes SLK đỗ bên trái bị xe Van VW T4 đi ngược chiều che khuất hoàn toàn từ F17–F20 rồi hiện lại ở F21–F24 — cần giữ nguyên một Track/một `gid` và bật cờ `occluded = true` ở các frame bị che kín thay vì tách ID.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung bước tự kiểm tra nhanh tọa độ/kích thước/cao độ `z` theo mặt đường từng frame và khoảng cách ≤ 40 m trước khi nộp `nop_bai/p1/<số>.json` để tránh lỗi khối lơ lửng, lún đất hoặc ngoài vùng gán.
- Thống nhất rõ quy ước phân lớp cho xe buýt thành phố (`Truck`) và cách xử lý vật bị che kín nhiều frame liên tiếp ngay từ bước hiệu chỉnh frame 0 và 12.
- Nhắc thành viên cập nhật thuộc tính `occlusion` (`0/1/2`) và `truncated` (`có/không`) ngay khi đặt khối ở Phase 1 thay vì để mặc định.
