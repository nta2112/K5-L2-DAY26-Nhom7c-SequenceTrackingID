# Báo cáo nhóm — Day 26

> **Trạng thái bản nháp (do Trương Duy Anh — vai trò QC kiêm viết báo cáo — khởi tạo):** Hiện repo đã có Phase 1 của STT 1 (`1.json`) và STT 2 (`2.json`); đang chờ đủ tệp Phase 1 (`3.json`, `4.json`) và Phase 2 (`1.json`–`4.json`) của cả 4 thành viên để cập nhật số liệu ghép cuối cùng từ `khac_biet_p1.csv` và `khac_biet_p2.csv`.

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
- Hiệu chỉnh frame 0 và frame 12: cần nhóm hoàn tất đối chiếu và cập nhật đầy đủ các quy ước đã chốt vào `QUYET_DINH.md` trước khi chốt ghép Phase 1.

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu sẽ được cập nhật chính xác từ `khac_biet_p1.csv` và `khac_biet_p2.csv` sau khi trưởng nhóm chạy `tools/ghep.py` với đủ 4 tệp của nhóm:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | Chờ ghép đủ 4 tệp | Chờ xử lý | Sẽ cập nhật sau khi chạy `tools/ghep.py` (kiểm chéo sơ bộ `1.json` ghi nhận 10 mục trong `KIEM_CHEO.md`) |
| Phase 2 (`khac_biet_p2.csv`) | Chờ ghép đủ 4 tệp | Chờ xử lý | Sẽ cập nhật sau khi chạy `tools/ghep.py --track` |

## 4. Ba ca khó nhất

Sẽ hoàn thiện đầy đủ 3 ca khó nhất của cả nhóm sau khi hoàn tất ghép Phase 1 và Phase 2 (tạm ghi nhận các ca nổi bật phát hiện trong bước kiểm chéo `1.json`):

1. **Vật ở ranh giới phạm vi 40 m và vùng nhìn camera (frame 0–4):** Một số khối Car/Pedestrian ở khoảng cách 40,3–48,8 m hoặc có `x < 0` cần đối chiếu chặt giữa point cloud và ảnh camera để thống nhất có gán hay bỏ theo `GUIDELINE.md`.
2. **Ổn định cao độ `z` và kích thước qua các frame (frame 1–4):** Một số khối Car bị nhấc khỏi mặt đường (`z = +1,81 m` tại frame 3, `z = -0,05 m` tại frame 1) và Pedestrian có kích thước vượt xa mức tham khảo `0,6 × 0,6 × 1,75 m`, đòi hỏi phải soi đủ 3 hình chiếu (Top, Side, Front).
3. **Hướng mũi khối (`yaw`) của Cyclist và đánh dấu `occlusion` (frame 2–4):** Cyclist bị đảo hướng gần 180° giữa frame 2 và frame 3; đồng thời cần rà lại `occlusion = 0/1/2` cho các vật bị che khuất một phần thay vì để mặc định `0`.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung bước tự kiểm tra nhanh tọa độ/kích thước/cao độ `z` và khoảng cách ≤ 40 m trước khi nộp `nop_bai/p1/<số>.json` để tránh các lỗi khối lơ lửng hoặc ngoài vùng gán.
- Thống nhất quy tắc kiểm tra ảnh camera song song point cloud cho mọi vật ở biên ảnh hoặc phía sau xe ghi hình ngay từ buổi hiệu chỉnh frame 0 và 12.
- Nhắc thành viên cập nhật thuộc tính `occlusion` (`0/1/2`) ngay khi đặt khối thay vì để mặc định `0`.
