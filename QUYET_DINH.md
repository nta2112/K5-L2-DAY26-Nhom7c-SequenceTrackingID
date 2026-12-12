# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Phase 2, cấp `gid` | Đồng bộ `gid` giữa 4 khúc khi ghép Phase 2 như thế nào? | Đánh số `gid` thống nhất 1-32 cho toàn bộ 32 đối tượng xuyên suốt frame 0-24, khớp theo vị trí 3D và nhãn ở các frame giáp ranh (4, 9, 15) và cập nhật đầy đủ vào `SO_ID.csv`. | Nhóm |
| 2 | Frame 9-24, Truck `(30.1, 0.3)` | Truck của STT 3 (frame 9-14) và Truck `(40.8, 0.2)` của STT 4 (frame 15-24) có phải cùng một xe không? | Cùng một xe vì vị trí liền mạch 38,8 -> 40,8 m và kích thước giống hệt nhau: ghép chung `gid` trong `SO_ID.csv` và `nhom_p2.json`. | 3 (Việt Anh) |
| 3 | Frame 4, 9, 12, 15 | Hiệu chỉnh frame 12 và các vật ở frame gối 4, 9, 15 | Đã chốt gán `gid` đồng bộ cho các cặp đối tượng ở frame gối 4, 9, 15 và ghi nhận kết quả hiệu chỉnh frame 12 vào quy chuẩn chung của nhóm. | Nhóm |
