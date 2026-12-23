# Phạm vi MVP đề xuất

**Proposed · Chờ chủ dự án và mentor review** · [Vấn đề](problem-statement.md) · [Nguồn E1–E7](user-research.md)

## Một tác vụ để thử trước

Người thiết kế QC có sẵn một bảng chỉ tiêu. Họ muốn kiểm tra dữ liệu và tính giới hạn trước khi tiếp tục cấu hình biểu mẫu. Đề xuất thử với **một mẫu .xlsx cố định, một sheet, một đơn vị mm**, có hướng dẫn và lỗi bằng tiếng Việt. Đầu ra là một bản Excel mới để người thiết kế xem xét. Khả năng đưa file này vào Designer cần kiểm chứng riêng.

| Ưu tiên | Phạm vi | Lý do |
| --- | --- | --- |
| P0 | Đọc mẫu, kiểm tra từng dòng, tính Min/Max cho cả bảng, Preview lỗi và xuất bản hợp lệ. | Đo chi phí chuẩn bị và sửa lỗi theo H1, H2. |
| P1 | Cấu hình hàng loạt tùy chọn, Master Template, so sánh hai bản và đề nghị kế thừa từng cấu hình. | Cần biết thao tác nào lặp lại và cách nhận diện cùng một chỉ tiêu. |
| P2 | Tạo mới tự do, nhận diện nhiều bố cục, giữ Merge/Border/Formatting, Duplicate Detection giữa các mẫu, Incremental Update và Version Management đầy đủ. | Cần thêm mẫu, quy tắc định danh, phạm vi lịch sử và thử nghiệm độ tương thích. |

P0 chỉ phát hiện mã dòng trùng trong một bảng. Việc phát hiện hai biểu mẫu trùng là bài toán khác. Ngoài MVP còn có phát hành trực tiếp, thay thế Add-in, nhập kết quả trên tablet, phân quyền, Offline Sync, Reporting và AI.

[Bảng giả lập](form-walkthrough.md) tách mỗi hạng mục số thành một hàng. E7 cho thấy mẫu công việc có thể dùng hai hàng cho một hạng mục và có cả kết quả dạng chữ. Năm cột của BR-01 mô tả yêu cầu đo. Các cột kết quả đánh số trên mẫu thuộc bước nhập liệu. Chưa xác định được vị trí đo từ các ảnh.

## User Stories cho người thiết kế QC

| ID | Tôi muốn… | Để… | Căn cứ | Quy tắc và nghiệm thu |
| --- | --- | --- | --- | --- |
| US-01 | Mở bảng và biết chính xác dòng nào thiếu hoặc trùng dữ liệu | Sửa ở nguồn trước khi cấu hình | E4, giả thuyết H2 | BR-01, BR-02 · AC-01–03, AC-10–13 |
| US-02 | Tính giới hạn cho các dòng theo cùng quy ước | Tránh gõ lại từng cặp giá trị | E1, giả thuyết H1 | BR-03 · AC-04–06 |
| US-03 | Xem kết quả và xuất một bản riêng sau khi sửa lỗi | Đối chiếu với bản gốc trước khi bàn giao | E4, E6 | BR-04 · AC-07–13 |

## Business Rules cần xác nhận

- **BR-01** — Mẫu có năm cột bắt buộc gồm mã chỉ tiêu, tên, kích thước danh nghĩa, sai lệch dưới và sai lệch trên. Ba cột cuối là số theo mm. Ô trống khác số 0. Từ chối cấu trúc ngoài mẫu, không tự đoán cột.
- **BR-02** — So sánh mã dạng text sau khi bỏ khoảng trắng hai đầu, giữ số 0 đầu và phân biệt chữ hoa với chữ thường. Nếu trùng, đánh dấu mọi dòng liên quan. Khi đã xác định vị trí đo, cảnh báo ở mọi dòng cùng mã dù vị trí hoặc thông số giống hay khác nhau. Nếu cùng vị trí nhưng khác thông số, nêu rõ trường và giá trị khác nhau của từng dòng. Giữ nguyên dữ liệu khi xuất. Mẫu hiện chưa có cột vị trí. Cần xác minh cách nhận biết vị trí, không tự suy ra từ thứ tự dòng.
- **BR-03** — Dùng sai lệch có dấu. Min = danh nghĩa + sai lệch dưới. Max = danh nghĩa + sai lệch trên. Yêu cầu sai lệch dưới ≤ sai lệch trên. Không tự đổi dấu, đổi chỗ, quy đổi đơn vị hoặc làm tròn ngầm.
- **BR-04** — Hiện lỗi và cảnh báo bằng tiếng Việt kèm vị trí và lý do. Các cảnh báo theo BR-02 không chặn xuất và không yêu cầu xác nhận. Vẫn chặn xuất nếu còn lỗi khác. Người dùng sửa file nguồn rồi nhập lại. Khi hợp lệ, xuất file mới giữ thứ tự và các giá trị nguồn, thêm Min và Max. Không ghi đè file gốc.

## Acceptance Criteria dự thảo

Dữ liệu dưới đây hoàn toàn tổng hợp. Các kết quả là kỳ vọng cho test tương lai.

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-01 | Thiếu cột sai lệch dưới | Import | Nêu tên cột thiếu, dừng xử lý và chặn xuất. |
| AC-02 | Dòng 8 thiếu tên, dòng 9 có chữ trong cột số | Import | Báo đúng cả hai vị trí, không thay bằng 0. |
| AC-03 | Mã `01`, ` 01 ` và `1` | Kiểm tra trùng | Đánh dấu hai dòng đầu, giữ mã thứ ba riêng. |
| AC-04 | Danh nghĩa 10, dưới −0,10, trên +0,20 | Tính giới hạn | Min = 9,90 và Max = 10,20 mm. |
| AC-05 | Danh nghĩa 10, cả hai sai lệch bằng 0 | Tính giới hạn | Hai giới hạn cùng bằng 10 mm theo quy ước đề xuất. |
| AC-06 | Dưới +0,20 và trên +0,10 | Kiểm tra | Báo sai thứ tự, không tự hoán đổi. |
| AC-07 | Bảng 50 dòng còn một mã thiếu | Preview | Hiện dòng và cột lỗi bằng tiếng Việt, chặn xuất. |
| AC-08 | Sửa xong và nhập lại 50 dòng hợp lệ | Xuất rồi mở lại | Đủ 50 dòng đúng thứ tự, 100 giá trị giới hạn khớp đáp án, file nguồn nguyên vẹn. |
| AC-09 | Không thể ghi file đích | Xuất | Báo thất bại, không thông báo thành công, file nguồn nguyên vẹn. |
| AC-10 | Dòng 8 và 12 cùng mã `CT-17`, đã xác định lần lượt là vị trí trái và phải. Bảng không có lỗi khác. | Preview rồi xuất | Cảnh báo ở cả hai dòng, cho phép xuất và giữ nguyên cả hai dòng. |
| AC-11 | Như AC-10 nhưng dòng 20 thiếu mã. | Preview rồi thử xuất | Vẫn cảnh báo ở dòng 8 và 12. Báo lỗi tại dòng 20 và chặn xuất theo AC-07. |
| AC-12 | Dòng 8 và 12 cùng mã `CT-17`, cùng vị trí trái và cùng thông số kỹ thuật. Bảng không có lỗi khác. | Preview rồi xuất | Cảnh báo ở cả hai dòng, cho phép xuất ngay và giữ nguyên cả hai dòng trong file mới. |
| AC-13 | Dòng 8 và 12 cùng mã `CT-17`, cùng vị trí trái, Min cùng bằng 9,90 mm. Max lần lượt là 10,15 và 10,20 mm. Không có lỗi khác. | Preview rồi xuất | Cảnh báo Max khác nhau ở cả hai dòng, nêu đúng giá trị từng dòng. Cho phép xuất không cần xác nhận và giữ cả hai giá trị Max. |

## Điều kiện trước khi chốt P0

Xác nhận quy ước dấu, precision, cách xử lý sai lệch một phía, cách nhận diện vị trí đo, cách xử lý mã lặp khi chưa rõ vị trí và đầu ra dùng được tại bước tiếp theo. Nếu đặt lệnh Add-in mới là phần chiếm nhiều thời gian, cần thử tác động của P0 lên toàn quy trình trước khi đầu tư vào giao diện hay lưu phiên bản. [Kế hoạch đo](user-research.md)
