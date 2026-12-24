# Nghiên cứu người dùng

**In Progress** · [Vấn đề](problem-statement.md) · [Đối chiếu tài liệu hãng](competitor-analysis.md)

## Bằng chứng hiện có

E1–E6 dựa trên lời kể của **một người** sử dụng Excel và ConMas i-Reporter trong sản xuất. E7 dựa trên bốn ảnh công việc do chủ dự án cung cấp. Chưa có số đo thời gian độc lập hoặc quan sát trực tiếp thao tác.

| ID | Ghi nhận | Giới hạn diễn giải |
| --- | --- | --- |
| E1 | Thiết kế Excel và đặt lệnh Add-in được xem là hai công đoạn tốn thời gian nhất. | Chưa biết tỷ trọng từng bước. |
| E2 | Theo lời kể đã được làm rõ, gần 60 phút cho 50 dòng gồm cả chuẩn bị biểu mẫu và nhập kết quả. | Chưa đo riêng từng công đoạn, chưa rõ đơn vị “dòng” và có tính thời gian chờ hay không. |
| E3 | Người dùng ước tính khoảng 90 phút cho 100 dòng. | Chưa đo. Không ngoại suy quan hệ tuyến tính. |
| E4 | Thiết kế sai hoặc thiếu dữ liệu có thể dẫn đến làm lại. | Chưa biết loại lỗi, tần suất và chi phí sửa. |
| E5 | Khi import lại, người dùng cho biết phải tạo mới, gặp nhiều ID và khó biết bản nào hoàn chỉnh. | Chưa phân biệt định nghĩa độc lập, Revision và bản nhập liệu. |
| E6 | Người dùng gặp khó khăn vì giao diện họ sử dụng chưa có tiếng Việt. | Chưa xác minh phiên bản, cấu hình ngôn ngữ hoặc ảnh hưởng tới thời gian. |
| E7 | [Đếm trên ảnh Excel, Designer và iPad](form-walkthrough.md#đếm-trên-ảnh). Hai trang iPad có 24 hạng mục và 121 giá trị hiển thị. | Mẫu TEST. Chưa biết số lần nhập tay, cách phân biệt vị trí đo hay nguồn đánh giá dòng. |

## Buổi quan sát tiếp theo · Proposed

Đề nghị người tham gia tự thao tác trên dữ liệu tổng hợp. Không thu file thật, mã định danh, ảnh nội bộ hay thông tin cá nhân. Ghi các bước bằng mô tả ẩn danh khi có sự đồng ý.

1. “Ở lần gần nhất, anh/chị bắt đầu chuẩn bị lúc nào, khi nào bắt đầu nhập kết quả và khi nào kiểm tra xong?” Hỏi thêm khoảng chờ nào đã được tính trong E2.
2. “Có thể làm thử ba dòng có cấu hình giống nhau và một dòng ngoại lệ không?” Đếm thao tác lặp và ghi chỗ phải tra cứu.
3. “Lần gần nhất phát hiện thiếu dữ liệu, anh/chị thấy lỗi ở đâu và đã sửa những bước nào?” Hỏi thêm một lần sửa thành công mà không phải làm lại.
4. “Khi đổi một dòng, anh/chị mở file nào, chọn thao tác nào trong Designer và tìm bản vừa sửa bằng cách nào?” Ghi loại ID, quan hệ lịch sử, quyền, phiên bản phần mềm và cấu hình còn giữ được.
5. “Nếu chỉ nhận một bảng Excel đã kiểm tra, anh/chị còn phải làm gì để phát hành?” Xác định việc nhập lại hoặc cấu hình lại phát sinh.

## Observation Sheet

**Phiếu quan sát đề xuất** · Chưa có số đo thời gian. E2 gộp cả chuẩn bị và nhập kết quả. Cần đo riêng từng phần trước khi chọn baseline cho P0.

Dùng [bảng nguồn, hướng dẫn và đáp án](form-walkthrough.md) cho hai lượt độc lập. Trong bài thử, “50 dòng” quy ước là 50 hạng mục. Chỉ dùng dữ liệu tổng hợp trong môi trường được phép, dừng trước thao tác phát hành thật. Nếu không có môi trường nhập thử, ghi “chưa quan sát” ở mốc tương ứng.

| Lượt | Tác vụ | Điểm cần đối chiếu |
| --- | --- | --- |
| A · Tạo mới | Chuẩn bị biểu mẫu từ yêu cầu của 50 chỉ tiêu. | Đủ 50 dòng, đúng giới hạn theo đáp án và ghi số lần phải sửa sau khi cấu hình. |
| B · Sửa mẫu | Bắt đầu từ bản hợp lệ có sẵn. Chỉ đổi sai lệch trên của CT-17 theo [Bài 01](../01-learning/top-down.md). | Max mới 10,15 mm, 49 dòng khác giữ nguyên. Ghi số lệnh cần đặt lại và quan hệ giữa các bản. |

Ghi giờ thực tế của từng sự kiện theo cùng một đồng hồ. Tách thời gian chờ khỏi thời gian thao tác trong từng khoảng. Nếu nhiều người tham gia, ghi rõ ai thực hiện theo vai trò, tránh cộng trùng thời gian diễn ra đồng thời.

| Mốc | Sự kiện | Khoảng đo kết thúc tại mốc này |
| --- | --- | --- |
| T0 | Nhận yêu cầu và dữ liệu nguồn | Bắt đầu lượt. |
| T1 | Bảng Excel đã đối chiếu đủ 50 dòng, sẵn sàng chuyển sang cấu hình | T1 − T0 đo chuẩn bị bảng. |
| T2 | Hoàn tất thiết lập lệnh và cấu hình, xác định đúng bản sẵn sàng phát hành | T2 − T1 đo công việc chuyển tiếp. |
| T3 | Bắt đầu nhập kết quả trên mẫu thử | T3 − T2 ghi riêng thời gian chờ và bàn giao. |
| T4 | Kết thúc nhập và kiểm tra kết quả của 50 dòng | T4 − T3 đo nhập và kiểm tra kết quả. |

Nếu thao tác đặt lệnh xen kẽ với dựng bảng, ghi thời điểm chuyển việc và cộng riêng từng loại thao tác. Khi đó chỉ dùng T1 làm mốc bàn giao, không quy toàn bộ T1 − T0 cho Excel. Nếu chỉ nhập thử CT-17, ghi số dòng thực tế và không dùng lượt đó để so thời gian nhập 50 dòng.

**Mẫu ghi cho mỗi lượt** — Sao chép phần sau vào ghi chú quan sát. Bỏ thông tin nhận dạng trước khi tổng hợp.

| Trường cần ghi | Nội dung cần thu |
| --- | --- |
| Bối cảnh | Lượt A hoặc B, cách làm, vai trò, phiên bản phần mềm, quyền thao tác, số hạng mục và số hàng Excel tương ứng. |
| Cấu hình và nhập liệu | Đếm riêng số trường cấu hình, số cặp hạng mục và cột mẫu có kết quả, số giá trị hiển thị, số thao tác nhập hoặc chọn, số lần sửa. Ghi rõ phần điền sẵn. |
| Thời gian | T0, T1, T2, T3, T4 và các khoảng chờ. Ghi lý do nếu thiếu mốc. |
| H1 · Thao tác lặp | Số dòng đặt giới hạn thủ công, số dòng dùng lại, thời gian tra cứu tiêu chuẩn. |
| H2 · Vòng sửa | Lỗi đầu tiên xuất hiện ở đâu, phát hiện tại bước nào, số lần quay lại Excel, lỗi bỏ sót và cảnh báo sai. |
| H3 · Revision | File gốc hay file xuất từ Designer, tạo mới hay sửa bản cũ, lịch sử có liên tục không, bao nhiêu dòng phải đặt lại lệnh. |
| Kết quả | Đầu ra đã đối chiếu, điểm dừng, thao tác cần làm tiếp, một trường hợp không phải làm lại nếu có. |

## Cách so sánh

- So cùng tác vụ giữa hai cách làm. Không lấy lượt A làm baseline cho lượt B. Khi thử một phương án mới, dùng hai bộ dữ liệu tương đương, có đáp án độc lập và đổi thứ tự thử để giảm ảnh hưởng của việc đã quen bài.
- So T1 − T0 khi hai cách có cùng đầu ra bảng. So thêm T2 − T0 để phát hiện công việc bị chuyển sang cấu hình. T4 − T0 chỉ mô tả toàn lượt khi quan sát đủ các bước liên tiếp. Cần hỏi lại E2 có tính thời gian chờ hay không.
- Báo cáo từng cặp kết quả, số lượt và lỗi. Mốc không quan sát được phải để riêng, không quy thành 0 phút. Chưa chốt chỉ số áp dụng cho mục tiêu 15–20 phút.

**Ví dụ minh họa, không phải số liệu phỏng vấn** — Cách hiện tại mất 20 phút chuẩn bị và 10 phút cấu hình. Cách thử nghiệm mất 12 phút chuẩn bị và 18 phút cấu hình. Cả hai mất 30 phút đến T2. Tiết kiệm 8 phút ở bảng nguồn chưa mang lại lợi ích về tổng thời gian đến T2. Cần đối chiếu tiếp chất lượng và số vòng sửa.
