# Nghiên cứu người dùng

**In Progress** · [Vấn đề](problem-statement.md) · [Đối chiếu tài liệu hãng](competitor-analysis.md)

## Bằng chứng hiện có

Nguồn là tóm tắt một cuộc phỏng vấn với **một người** sử dụng Excel và ConMas i-Reporter trong sản xuất. Chưa có phép đo độc lập, mẫu đại diện hoặc quan sát trực tiếp trong bộ tài liệu này.

| ID | Ghi nhận | Giới hạn diễn giải |
| --- | --- | --- |
| E1 | Thiết kế Excel và đặt lệnh Add-in được xem là hai công đoạn tốn thời gian nhất. | Chưa biết tỷ trọng từng bước. |
| E2 | Người dùng kể rằng nhập liệu và kiểm tra 50 dòng mất gần 60 phút. | Chưa rõ điểm bắt đầu, kết thúc và phần thời gian thiết kế. |
| E3 | Người dùng ước tính khoảng 90 phút cho 100 dòng. | Chưa đo. Không ngoại suy quan hệ tuyến tính. |
| E4 | Thiết kế sai hoặc thiếu dữ liệu có thể dẫn đến làm lại. | Chưa biết loại lỗi, tần suất và chi phí sửa. |
| E5 | Khi import lại, người dùng cho biết phải tạo mới, gặp nhiều ID và khó biết bản nào hoàn chỉnh. | Chưa phân biệt định nghĩa độc lập, Revision và bản nhập liệu. |
| E6 | Người dùng gặp khó khăn vì giao diện họ sử dụng chưa có tiếng Việt. | Chưa xác minh phiên bản, cấu hình ngôn ngữ hoặc ảnh hưởng tới thời gian. |

## Buổi quan sát tiếp theo · Proposed

Đề nghị người tham gia tự thao tác trên dữ liệu tổng hợp. Không thu file thật, mã định danh, ảnh nội bộ hay thông tin cá nhân. Ghi các bước bằng mô tả ẩn danh khi có sự đồng ý.

1. “Ở lần gần nhất, anh/chị nhận đầu vào gì và bàn giao kết quả gì?” Yêu cầu chỉ rõ mốc tương ứng với 50 dòng ở E2.
2. “Có thể làm thử ba dòng có cấu hình giống nhau và một dòng ngoại lệ không?” Đếm thao tác lặp và ghi chỗ phải tra cứu.
3. “Lần gần nhất phát hiện thiếu dữ liệu, anh/chị thấy lỗi ở đâu và đã sửa những bước nào?” Hỏi thêm một lần sửa thành công mà không phải làm lại.
4. “Khi đổi một dòng, anh/chị mở file nào, chọn thao tác nào trong Designer và tìm bản vừa sửa bằng cách nào?” Ghi loại ID, quan hệ lịch sử, quyền, phiên bản phần mềm và cấu hình còn giữ được.
5. “Nếu chỉ nhận một bảng Excel đã kiểm tra, anh/chị còn phải làm gì để phát hành?” Xác định việc nhập lại hoặc cấu hình lại phát sinh.

## Cách đo đề xuất

- Chuẩn bị hai bộ tương đương, mỗi bộ 50 dòng tổng hợp cùng độ khó, có đáp án độc lập và lỗi cài sẵn. Đo tạo mới và sửa mẫu riêng. Đổi thứ tự hai cách làm giữa các lượt để giảm ảnh hưởng của việc đã quen bài.
- Bắt đầu khi nhận bảng nguồn và yêu cầu. Kết thúc khi người kiểm tra đối chiếu đủ 50 dòng, xác nhận bảng sẵn sàng cho bước tiếp theo. Nếu công việc cần tới Designer, đo thêm thời gian từ bàn giao đến cùng trạng thái sẵn sàng phát hành ở cả hai cách.
- Ghi từng lượt theo công đoạn, phút thao tác, phút chờ, số lần sửa sau bàn giao, lỗi bỏ sót, cảnh báo sai và số dòng phải cấu hình lại. Ghi rõ lượt dừng giữa chừng và nguyên nhân.
- Báo cáo từng cặp kết quả và số lượt. Khi đủ lượt, so sánh trung vị trên cùng mốc đo. Kiểm tra lại E2 trước khi dùng làm baseline. Mục tiêu 15–20 phút cho 50 dòng chỉ là đề xuất, cần xem cả lỗi và công việc phát sinh ở bước sau.

**Điều kiện ra quyết định** — Nếu E2 bao gồm nhập kết quả tại hiện trường, tách và đo lại thời gian chuẩn bị. Nếu bước chuyển sang Designer xóa lợi ích tiết kiệm, xem lại đầu ra của MVP trước khi triển khai.
