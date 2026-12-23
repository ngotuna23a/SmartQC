# Bài 02 · Requirements Engineering

[Learning Roadmap](README.md) · [Bài 01](top-down.md) · [Phạm vi P0 đề xuất](../02-product/mvp-scope.md)

**Hai dòng cùng mã CT-17 có phải lỗi không?** Câu trả lời phụ thuộc vào thứ mà mã này đại diện. Nếu mã định danh một dòng duy nhất, dòng thứ hai có thể do sao chép nhầm. Nếu mã định danh một đặc tính cần đo ở nhiều vị trí, hai dòng có thể đều cần thiết.

Mục tiêu bài học là viết yêu cầu mà người thiết kế QC và người kiểm thử có thể cùng kiểm tra. Toàn bộ ví dụ dưới đây là dữ liệu tổng hợp. Quy tắc mã duy nhất vẫn chờ xác nhận.

## 1. Từ lời kể đến yêu cầu

| Căn cứ | Nội dung | Câu hỏi để kiểm chứng |
| --- | --- | --- |
| [E4 · Lời kể](../02-product/user-research.md) | Thiết kế sai hoặc thiếu dữ liệu có thể dẫn đến làm lại. | Lần gần nhất phải làm lại vì lỗi gì? |
| [H2 · Giả thuyết](../02-product/problem-statement.md) | Bắt lỗi trên bảng nguồn có thể giảm số vòng sửa sau khi chuyển sang Designer. | Lỗi đã có trong Excel hay chỉ phát sinh lúc đặt lệnh? |
| US-01 · User Story | Là người thiết kế QC, tôi muốn biết các dòng thiếu hoặc trùng dữ liệu để sửa trước khi cấu hình. | Biết vị trí lỗi có đủ để sửa tại nguồn không? |
| BR-02 · Business Rule | So sánh mã dạng text sau khi bỏ khoảng trắng hai đầu, giữ số 0 đầu và phân biệt hoa thường. | Trong một bảng, mã có xác định duy nhất một dòng không? |
| AC-03 · Acceptance Criterion | Với `01`, ` 01 ` và `1`, đánh dấu hai dòng đầu và giữ dòng thứ ba riêng. | Đã kiểm tra cả dòng phải báo và dòng phải bỏ qua chưa? |

E4 chưa cho biết mã trùng từng gây làm lại. Nhánh kiểm tra trùng của US-01 là một cách đề xuất để thử H2. Một test đạt AC-03 chỉ cho thấy kết quả khớp quy tắc đã viết. Muốn biết quy tắc có ích, cần quan sát số vòng sửa và cảnh báo sai.

## 2. Review US-01 theo INVEST

Dùng sáu tiêu chí từ [Bill Wake, INVEST in Good Stories](https://xp123.com/invest-in-good-stories-and-smart-tasks/) để tìm điểm cần làm rõ trước khi ước lượng.

| Tiêu chí | Đánh giá dự thảo | Cách làm rõ |
| --- | --- | --- |
| Independent · Độc lập | Có thể kiểm tra trùng khi đã có danh sách mã, không cần tính Min/Max hoặc xuất file. | Dùng một bảng nhỏ để chứng minh giá trị riêng của việc tìm trùng. |
| Negotiable · Có thể trao đổi | Khi đã biết vị trí đo, mã lặp chỉ gây cảnh báo, kể cả khi hai dòng cùng vị trí có thông số khác nhau. | Cần làm rõ trường hợp chưa xác định được vị trí đo. |
| Valuable · Có giá trị | Chỉ rõ hai dòng có thể giúp sửa nhanh hơn. Mức tiết kiệm chưa đo. | Ghi số lần quay lại Excel và số cảnh báo bị người dùng bác bỏ. |
| Estimable · Có thể ước lượng | Chưa rõ mã có duy nhất trong một sheet hay phụ thuộc vị trí đo. | Xin một ví dụ hợp lệ và một ví dụ sai, cùng có mã lặp. |
| Small · Đủ nhỏ | US-01 bao gồm thiếu cột, lỗi từng ô và lỗi giữa các dòng. | Review riêng phần mã trùng trước. Giữ nguyên ID của story gốc. |
| Testable · Kiểm thử được | AC-03 có kết quả cụ thể cho khoảng trắng và số 0 đầu. | Bổ sung tình huống chỉ khác chữ hoa, chữ thường và kiểm tra hai vị trí đo. |

## 3. Đặc tả ngắn cho phần kiểm tra mã trùng

**Use Case đề xuất** — Người thiết kế QC kiểm tra danh sách mã trước khi cấu hình. Điều kiện đầu vào là một bảng đã nhận diện được cột mã. Người dùng vẫn giữ file gốc.

1. Người thiết kế chọn bảng. Nếu thiếu cột bắt buộc, áp dụng AC-01 và dừng trước bước so sánh.
2. Với mã có giá trị, tạo giá trị dùng để so sánh theo BR-02. Mã thiếu cần báo riêng theo BR-01. Giữ nguyên giá trị gốc để người dùng đối chiếu.
3. Hiển thị tất cả vị trí thuộc từng nhóm trùng. Nếu còn lỗi, chặn xuất theo BR-04. Người dùng sửa ở nguồn rồi nhập lại.
4. Nếu chỉ còn cảnh báo theo BR-02, cho phép xuất và giữ nguyên cả hai dòng.

### Ví dụ Given / When / Then

| Given · Dữ liệu đầu vào | When · Thao tác | Then · Kết quả dự kiến theo BR-02 |
| --- | --- | --- |
| Dòng 8 là `CT-17`, dòng 12 là ` CT-17 `, dòng 13 là `ct-17`. | Kiểm tra mã trùng. | Báo cả dòng 8 và 12. Dòng 13 khác chữ hoa, chữ thường nên nằm ngoài nhóm. |
| Người dùng đổi mã dòng 12 thành `CT-18`. Các dòng khác giữ nguyên và không có mã nào khác trùng. | Nhập lại và kiểm tra. | Không còn cảnh báo trùng ở dòng 8 và 12. |

### Phản ví dụ cho giả định mỗi mã chỉ xuất hiện một lần

**Given** — Hai dòng đều có mã `CT-17`. Người thiết kế cho biết một dòng dùng cho vị trí trái và một dòng dùng cho vị trí phải.

**When** — Người thiết kế xem Preview của bảng không có lỗi khác.

**Then** — Cảnh báo ở cả hai dòng và cho phép xuất. Thông báo gợi ý là “Mã CT-17 xuất hiện ở dòng 8 và 12. Hãy kiểm tra lại vị trí đo.”

[AC-10 và AC-11](../02-product/mvp-scope.md) phân biệt cảnh báo này với lỗi thiếu mã ở một dòng khác. Theo AC-12, nếu cả hai dòng CT-17 cùng đo bên trái với thông số giống nhau, vẫn cảnh báo và cho phép xuất ngay, giữ cả hai dòng.

**AC-13 · Cùng vị trí, khác giới hạn** — Cảnh báo gợi ý là “CT-17 bên trái có Max khác nhau. Dòng 8 là 10,15 mm, dòng 12 là 10,20 mm.” Nếu từng dòng hợp lệ và bảng không còn lỗi khác, cho phép xuất ngay và giữ nguyên hai giá trị. Nếu một dòng có Min lớn hơn Max, vẫn chặn xuất theo BR-03 và BR-04.

Mẫu P0 có năm cột, chưa có cột vị trí. Cần xác minh người thiết kế phân biệt trái và phải bằng dữ liệu nào.

## 4. Bài tự làm và tiêu chí review

Chuyển sang **H1 và US-02**. Giả sử một bảng ghi sai lệch dưới bằng số có dấu, còn bảng khác chỉ ghi độ lớn và đặt dấu trừ trong tiêu đề cột.

1. Viết một User Story theo vai trò, nhu cầu và lợi ích. Chỉ rõ phần nào dựa trên E1 và phần nào là giả định.
2. Đánh giá đủ sáu tiêu chí INVEST. Với mỗi điểm chưa rõ, nêu một câu hỏi có thể thay đổi phạm vi.
3. Viết một phản ví dụ Given/When/Then cho BR-03. Dùng số cụ thể để người khác tính lại được Min và Max. Tách kết quả theo quy tắc hiện tại khỏi kết quả cần người có chuyên môn xác nhận.
4. Chọn một chỉ số trong [phiếu quan sát](../02-product/user-research.md#observation-sheet) và nêu kết quả nào khiến bạn giảm ưu tiên US-02.

Mentor có thể review khi truy được từ lời kể đến quy tắc, tái hiện được ví dụ và thấy rõ câu hỏi còn mở. Việc hoàn thành bài tập được ghi nhận riêng với kết quả quan sát thực tế.
