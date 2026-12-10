# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

**Lý do thứ tự:** Đổi `owner` thành `assignee` trước để dữ liệu và logic cùng dùng một tên trường, đồng thời kiểm chứng báo cáo vẫn giữ nguyên trước khi thêm hành vi mới. Tiếp theo thêm Ánh riêng vào danh sách nhóm để báo cáo đếm thành viên mới mà không lẫn với thay đổi định dạng. Cuối cùng thêm mục việc chưa giao vào báo cáo chung; bước này dựa trên trường `assignee` đã thống nhất và chỉ mở rộng đầu ra sau khi các thay đổi nền đã ổn định.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi trường `owner` thành `assignee` trong dữ liệu và logic báo cáo; giữ nguyên đầu ra của hai báo cáo. | `npm test` và `node src/app.js 2026-12-11 Nam` | 4/4 test đạt; báo cáo riêng của Nam vẫn có 2 việc quá hạn, không có việc sắp đến hạn và giống hệt trước bước này. |
| 2 | Thêm Ánh vào danh sách nhóm, không thay đổi báo cáo của bước 1. | `npm test` và `node src/app.js 2026-12-11` | 4/4 test đạt; báo cáo chung có dòng `- Ánh: 0`; báo cáo riêng của Nam không đổi. |
| 3 | Thêm cuối báo cáo chung mục `Việc chưa giao:` gồm các việc chưa xong và chưa có người phụ trách. | `npm test` và `node src/app.js 2026-12-11` | 4/4 test đạt; hai dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; báo cáo riêng của Nam không đổi. |
