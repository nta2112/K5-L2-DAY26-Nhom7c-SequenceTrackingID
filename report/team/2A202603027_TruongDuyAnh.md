# Báo cáo cá nhân - Trương Duy Anh (2A202603027)

## 1. Thông tin thành viên

- Họ tên: Trương Duy Anh
- MSSV: 2A202603027
- Email: `duyanh211105@gmail.com`
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 15-24
- Vai trò trong nhóm: QC (kiêm viết báo cáo nhóm và kiểm hướng/kích thước theo phân công nhóm 4 người)

## 2. Phần việc phụ trách

- **Phase 1 (cuboid, frame 15-24):** Gán cuboid chế độ Shape cho toàn bộ vật đủ điều kiện (nhìn thấy trong ảnh camera, ≤ 40 m, ≥ 10 điểm LiDAR) ở frame 15-24 (kể cả frame gối 15 với Việt Anh), xuất `nop_bai/p1/4.json` và bản gốc `nop_bai/p1/goc/4.json`.
- **QC & kiểm hướng/kích thước:** Kiểm chéo vòng tròn khúc của người 1 (Nguyễn Trường An, frame 0-4) và rà soát sai lệch kích thước (> 15%), hướng (> 15°), cao độ và phạm vi gán; ghi nhận chi tiết vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`, frame 15-24):** Gộp cuboid của từng vật thành Track nhất quán xuyên suốt frame 15-24 (giữ nguyên `CUBOID SHAPE` và điền `gid` cho vật chỉ xuất hiện 1 frame ở frame 15), đánh dấu `occluded` cho các frame bị che khuất hoàn toàn và `outside` khi vật rời khỏi vùng gán, xuất `nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json` (sẵn sàng đồng bộ `gid` tại frame gối 15 với `SO_ID.csv` khi người 3 hoàn tất `3.json`).
- **Viết báo cáo nhóm:** Tổng hợp và cập nhật `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu tiêu chuẩn gán nhãn của nhóm theo `GUIDELINE.md` (5 lớp, phạm vi ≤ 40 m, ≥ 10 điểm LiDAR, nhìn thấy trong ảnh camera, đáy chạm mặt đường).
- **Phase 1 (cuboid, frame 15-24):** Hoàn thành **87 cuboid** ở chế độ **Shape** (`tracks = []`, `gid` để trống) trên đủ 10 frame 15-24, gồm **51 Pedestrian, 18 Car, 10 Truck, 8 Van**; phân bố theo frame lần lượt là `11, 10, 9, 9, 8, 8, 9, 8, 8, 7` (F15→F24). Thuộc tính đã gán đầy đủ theo hiện trạng thực tế trên ảnh camera và point cloud: `occlusion` (`0`: 64, `1`: 17, `2`: 6), `truncated` (`không`: 79, `có`: 8), `uncertain` (`không`: 87). Toàn bộ khối được căn đáy chạm sát mặt đường/vỉa hè thực tế theo từng frame (xử lý độ trôi cao độ `z` từ `-1,04 m` tại F15 lên `+0,49 m` tại F24) và không gán xe đạp dựng không người bên vỉa hè phải. Đã lưu `nop_bai/p1/4.json` và bản gốc `nop_bai/p1/goc/4.json`.
- **Kiểm chéo & sửa lỗi:** Thực hiện kiểm chéo Phase 1 cho khúc của người 1 (`nop_bai/p1/1.json`, frame 0-4, 75 cuboid) và rà soát kiểm hướng/kích thước đối với `nop_bai/p1/2.json` (Phong, frame 4-9) cùng frame gối 4 giữa `1.json` và `2.json`, ghi nhận 14 mục cụ thể vào `KIEM_CHEO.md` (khối vượt ngưỡng 40 m, khối Car lơ lửng tại `z = +1,81 m` ở F3, Cyclist đảo hướng gần 180°, `2.json` gán bằng chế độ Track thay vì Shape, thiếu/thừa 6 vật ở frame gối 4, 6 vật ngược hướng `143,6°-168,5°`, 10/14 vật khớp lệch kích thước > 15%, và toàn bộ khối để `occlusion = 0`). Phần kiểm tra bất đồng ở frame gối 15 với người 3 (Việt Anh) sẽ thực hiện ngay khi có `3.json`.
- **Phase 2 (tracking & `gid`, frame 15-24):** Hoàn thành **12 Track** và **1 `CUBOID SHAPE`** (vật xuất hiện duy nhất ở frame 15 - người đi bộ áo trắng mép phải), tổng **13 vật thể** (`gid` tạm đánh liên tiếp `1-13`, sẵn sàng ánh xạ lại theo `SO_ID.csv` qua frame gối 15 sau khi ghép nhóm), tương đương 92 khung hình-khối. Đã giữ nguyên một Track duy nhất và bật `occluded = true` cho 2 ca bị che khuất hoàn toàn rồi hiện lại: xe Mercedes SLK đen đỗ bên trái bị xe Van VW T4 che kín ở F17-F20 (`gid = 2`) và người đi bộ xa bên vỉa hè phải bị che thoáng qua ở F22 (`gid = 12`). Đã đặt `outside = true` tại frame kế tiếp khi vật rời khỏi vùng gán và lưu `nop_bai/p2/4.json` cùng `nop_bai/p2/goc/4.json`.

## 4. Bằng chứng

- Thông tin thành viên & phân công: `TEAM.md` (STT 4, MSSV `2A202603027`, frame 15-24)
- Biên bản kiểm chéo QC & kiểm hướng/kích thước: `KIEM_CHEO.md` (14 mục Phase 1: kiểm chéo `4 → 1`, rà soát `2.json`, và đối chiếu frame gối 4 giữa `1.json` & `2.json`)
- Bản gốc cá nhân: `nop_bai/p1/goc/4.json` (87 cuboid Shape), `nop_bai/p2/goc/4.json` (12 Track + 1 Shape 1-frame)
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Báo cáo nhóm (vai trò kiêm nhiệm): `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Trong khúc frame 15-24, điểm quan trọng nhất là kiểm soát cao độ mặt đường `z` theo từng frame (do hệ tọa độ cố định có độ dốc/trôi `z` từ `-1,04 m` lên `+0,49 m` giữa F15 và F24); nếu giữ nguyên `z` cố định thì khối sẽ bị lún hoặc lơ lửng khỏi mặt đường.
- Với các vật chỉ thấy mặt sau hoặc một phần (như xe buýt thành phố lớp `Truck` chỉ có đám điểm mặt sau ở khoảng cách ~22-24 m, hay xe SLK bị xe Van che kín từ F17-F20), cần giữ kích thước thật cố định trên toàn bộ Track và dùng đúng cờ `occluded` (khi che kín 0 điểm ở Phase 2) thay vì tách thành hai Track rời rạc.
- Qua kiểm chéo `1.json` và `2.json`, bài học lớn cho nhóm là cần chốt sớm quy ước vùng nhìn camera (`x > 0`, ≤ 40 m), chiều hướng mũi khối và cập nhật `occlusion` ngay ở Phase 1 để giảm bất đồng ở các frame gối.
