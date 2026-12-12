# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 15–21 | Pedestrian tại `(50.2, -6.2)` | Cách xe ~50 m, vượt ngưỡng 40 m theo guideline, cần xóa | Chưa |
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 15–24 | Truck tại `(40.8, 0.2)` | Cách xe 40,8 m (frame 15) đến 49,6 m (frame 24), vượt ngưỡng 40 m, cần xóa | Chưa |
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 20–24 | Pedestrian tại `(48.4, -5.1)` và `(47.6, -4.9)` | Cách xe ~48 m, vượt ngưỡng 40 m, cần xóa | Chưa |
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 15–24 | Nhóm 5 Pedestrian vỉa hè phải, x ≈ 16–19, y ≈ −4,6 đến −7,8 | Thiếu khối: nhóm này được STT 1, 2, 3 gán ở frame 0–15, mỗi người còn 150–900 điểm LiDAR ở frame 15–24; cần đối chiếu ảnh và bổ sung | Chưa |
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 16–24 | Pedestrian tại `(23.4, -8.7)` | Chỉ gán ở frame 15, các frame 16–24 vẫn còn 69–280 điểm LiDAR (vật đi dần tới `(25.3, -8.0)`); cần bổ sung | Chưa |
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 19–20 | 2 Pedestrian vỉa hè trái tại `(24.4, 8.3)` / `(24.5, 8.8)` | Khối dừng ở frame 17/18 nhưng frame 19–20 vẫn còn 50–72 điểm quanh `(25.1–25.4, 9.1)`; kiểm tra lại ảnh, nếu còn thấy thì gán tiếp | Chưa |
| Phase 1 | 3 (Việt Anh) → 4 (Duy Anh) | 17, 18, 22 | Pedestrian `(24.4, 8.3)` (f17), Pedestrian `(24.5, 8.8)` (f18), Van `(27.4, 3.8)` (f22) | Đáy khối ăn xuống mặt đường 0,30 / 0,32 / 0,47 m; nâng khối cho đáy chạm đất | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 0–4 | Car tại `(-38.2, 30.3)` | Khoảng cách ~48,8 m (vượt ngưỡng 40 m theo guideline) và ở phía sau (`x < 0`), cần kiểm tra lại ảnh camera và xóa nếu ngoài vùng gán | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 0–1 | Car tại `(41.2, 3.4)` / `(40.2, 3.5)` | Khoảng cách 41,3 m (frame 0) và 40,3 m (frame 1), vượt ngưỡng 40 m (từ frame 2 mới vào 39,4 m) | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 3 | Car tại `(35.9, 4.5)` | Cao độ `z = +1,81 m` bị lơ lửng cao bất thường so với mặt đường (frame 2 và 4 ở `z = -0,67` / `-0,57 m`) | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 1, 3 | Car tại `(24.4, 6.3)` (F1) và `(15.1, 6.5)` (F3) | Cao độ `z = -0,05 m` (F1) và `z = -0,21 m` (F3) bị nhấc khỏi mặt đường so với các frame lân cận (`z ≈ -0,8` đến `-1,0 m`) | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 2–4 | Cyclist tại `(-25.5, 6.0)` → `(-26.4, 4.9)` | Hướng `yaw` đảo gần 180° giữa frame 2 (`+51,1°`) và frame 3–4 (`-150,5°` / `-143,6°`); chiều cao `1,21–1,38 m` thấp và chiều dài nhảy từ `1,34 m` lên `1,78 m` (> 15%) | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 0–4 | Các khối có `x < 0` (Pedestrian/Cyclist/Car phía sau xe ghi hình) | Cần đối chiếu ảnh camera trên CVAT: guideline chỉ gán vật nhìn thấy trong ảnh camera, nếu không xuất hiện trong ảnh camera cần bỏ bớt | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 0–3 | Pedestrian tại `(19.6, -9.3)`, `(-11.0, 20.5)`, `(-26.7, 2.7)` | Kích thước quá lớn so với tham khảo `0,6 × 0,6 × 1,75 m` (cao tới `2,17–2,24 m`, dài/rộng tới `1,0–1,14 m`); cần ôm sát thân vật | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 0–4 | Car tại `(15.7, 6.1)` | Khối bị nghiêng nhẹ (`ry = 0,03`) và kích thước hơi nhỏ (`3,55–3,64 × 1,51 × 1,28 m`), cần kiểm tra lại trên 3 hình chiếu | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 4 | Pedestrian tại `(20.6, -9.2)` | Có ở frame 0–3 nhưng không thấy ở frame 4 (frame gối với người 2), cần kiểm tra có bị sót không | Chưa |
| Phase 1 | 4 (Duy Anh) → 1 (An) | 0–4 | Toàn bộ 75 khối | Tất cả đang để `occlusion = 0`; cần rà lại trên ảnh camera và point cloud để đặt đúng `1` hoặc `2` cho các vật bị che khuất | Chưa |
| Phase 1 | 4 (Duy Anh - QC) → 2 (Phong) | 4–9 | Toàn bộ `2.json` (`0` shape, `18` track, `34` keyframe) | Đang gán ở chế độ **Track** (chỉ đặt keyframe ở F4 và F9) thay vì chế độ **Shape** theo quy định Phase 1; toàn bộ `occlusion = 0` và có 6 track ở `x < 0` cần đối chiếu ảnh camera | Chưa |
| Phase 1 | 4 (Duy Anh - QC) → 1 (An) & 2 (Phong) | 4 (gối) | Thiếu/thừa vật ở frame gối (`16` vs `18` khối) | Chỉ có ở `1.json`: Car `(-38.2, 30.4)` (48,8 m > 40 m) và Pedestrian `(-9.9, 21.2)` (`x < 0`). Chỉ có ở `2.json`: Cyclist `(25.5, 4.2)` (25,9 m) và 3 Pedestrian tại `(34.5, -3.8)`, `(34.7, -5.3)`, `(34.8, -4.7)` (~35 m, cần kiểm tra An có sót không) | Chưa |
| Phase 1 | 4 (Duy Anh - QC) → 1 (An) & 2 (Phong) | 4 (gối) | 5 Pedestrian (`T5–T8`, `T10`) & 1 Cyclist (`T9`) | Lệch hướng `yaw` ngược chiều giữa 2 bản: 5 Pedestrian lệch `168,5°`, Cyclist tại `(-26.0, 5.2)` lệch `143,6°` (vượt xa ngưỡng 15°) | Chưa |
| Phase 1 | 4 (Duy Anh - QC) → 1 (An) & 2 (Phong) | 4 (gối) | 10/14 vật khớp bị lệch kích thước > 15% | Car `(24.2, 6.1)` lệch cao `20%` (`1,88` vs `1,50 m`); Cyclist `(-26.4, 4.9)` lệch dài `57%`/rộng `44%` (`1,78×0,65` vs `0,76×1,16 m`, `2.json` ngược dài–rộng); Pedestrian `(-25.8, 3.3)` ở `2.json` rộng `1,16 m` (lệch `42%`); 7 Pedestrian khác lệch dài/rộng `18–29%` (riêng `T7` lệch thêm `z`: `-0,60` vs `-0,98 m`) | Chưa |
