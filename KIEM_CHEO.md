# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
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
