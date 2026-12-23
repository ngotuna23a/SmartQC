# Vấn đề cần kiểm chứng

**In Progress · Problem Validation** · [Tổng quan](../../README.md) · [Bằng chứng ban đầu](user-research.md)

Người thiết kế biểu mẫu QC cần chuyển danh sách chỉ tiêu thành một biểu mẫu có đủ trường nhập và quy tắc kiểm tra. Khi sửa một chỉ tiêu, họ cần biết phần nào bị ảnh hưởng và bản nào sẵn sàng để cấu hình tiếp. Hiện chưa đo được công sức dành riêng cho từng bước.

## Ranh giới công việc

| Điểm trong quy trình | Khó khăn được kể lại | Điều cần quan sát |
| --- | --- | --- |
| Dựng bố cục trên Excel | Tốn thời gian thiết kế | Bao nhiêu thao tác lặp lại giữa các dòng hoặc giữa hai mẫu? |
| Thiết lập Excel Add-in | Cấu hình lệnh và kiểm tra mất công | Phần nào cần phán đoán, phần nào có thể áp dụng chung? |
| Sửa và import lại | Có lúc phải làm lại, khó tìm bản hoàn chỉnh | Mở định nghĩa cũ hay tạo mới? Cấu hình nào thực sự mất? |
| Phát hành và nhập kết quả | Có bước nhập trên iPad | Mốc nào được tính trong thời gian người dùng đã nêu? |

Đơn vị phân tích đề xuất là **một lần chuẩn bị hoặc sửa một biểu mẫu**. Tách thời gian chuẩn bị khỏi thời gian kiểm tra sản phẩm tại hiện trường. Một dòng chỉ tiêu mô tả yêu cầu đo. Kết quả đo thực tế thuộc lần kiểm tra sau đó.

## Giả thuyết có thể bác bỏ

| ID | Giả thuyết | Dấu hiệu cần đổi hướng |
| --- | --- | --- |
| H1 | Nhiều dòng cùng cấu trúc khiến việc đặt giới hạn lặp lại tốn thời gian. | Đa số chỉ tiêu cần cấu hình riêng hoặc thời gian chủ yếu nằm ở tra cứu tiêu chuẩn. |
| H2 | Phát hiện lỗi ngay trên bảng trước khi chuyển sang Designer giúp giảm số vòng sửa. | Lỗi chủ yếu xuất hiện khi thiết lập lệnh đặc thù trong Designer, dù bảng nguồn đúng. |
| H3 | Khó nhận diện bản hiện hành làm phát sinh thao tác cấu hình lại. | Người dùng tìm đúng Revision dễ dàng nhưng thay đổi bố cục khiến cấu hình cũ mất hiệu lực. |

Nếu hướng dẫn dùng Revision hoặc cải tiến mẫu Excel hiện có giải quyết được tình huống, cần đo lại phần công việc còn tốn thời gian trước khi mở rộng SmartQC.

## Câu hỏi quyết định phạm vi

1. Người dùng có thể dùng bảng Excel đã kiểm tra ở bước nào của công việc thật?
2. Sau khi tính cả thao tác chuyển dữ liệu và cấu hình còn lại, tổng thời gian có giảm mà vẫn bảo toàn nội dung không?
3. Việc chuẩn bị mẫu mới hay sửa mẫu cũ xảy ra thường xuyên hơn và có chi phí cao hơn?

[Phạm vi đề xuất](mvp-scope.md) ưu tiên kiểm tra H1 và H2. H3 cần quan sát lịch sử Revision trước khi thiết kế cơ chế quản lý phiên bản.
