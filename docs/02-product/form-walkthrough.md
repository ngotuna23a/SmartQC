# Từ mẫu công việc đến hai lượt quan sát

[Phiếu T0–T4](user-research.md#observation-sheet) · [Phạm vi đề xuất](mvp-scope.md) · [Tải bảng nguồn giả lập](samples/inspection-50.xlsx)

**Câu hỏi cần kiểm tra** — Sau khi có bảng Min/Max đúng, người thiết kế còn phải làm gì để dùng được các giới hạn đó trên mẫu thử? Ghi riêng thời gian chuyển dữ liệu và đặt lại lệnh. Chưa có lượt đo thực tế.

## Đọc bốn ảnh công việc · E7

Ngày 23/12/2026, chủ dự án cung cấp một ảnh Excel, một ảnh ConMas Designer và hai trang trên iPad có dấu `TEST`. Mẫu trên iPad khác mẫu Excel. Các ảnh cho biết bố cục ở từng nơi, chưa chứng minh một file đã đi qua cả ba bước. Chỉ lưu ghi nhận ẩn danh.

| Nơi quan sát | Điều nhìn thấy | Cách kiểm tra tiếp |
| --- | --- | --- |
| Excel | Một hạng mục có thể trải trên hai hàng. Hai sai lệch xếp dọc, khoảng Min–Max hiển thị chung. Có cả cặp sai lệch âm. | Nhờ người thiết kế chỉ ra hai sai lệch và cách tạo khoảng. Kiểm tra giá trị lưu và số chữ số hiển thị riêng. Ảnh không cho biết công thức hay vùng gộp chính xác. |
| Excel | Hai hạng mục khác số khoanh tròn có cùng kích thước, dung sai và thiết bị. Chưa thấy cột vị trí riêng. | Hỏi cách tìm từng vị trí khi đổi thứ tự. Chưa biết số khoanh tròn liên hệ với bản vẽ ra sao. Không suy ra mã trùng, trái hay phải. |
| Designer | Các vùng tô vàng trên mẫu và danh sách trường kiểu số, kiểu chọn một giá trị. | Chọn một hạng mục, đối chiếu từng trường với ô đích, kiểu dữ liệu, nguồn giới hạn và lệnh sau khi sửa. Đếm thao tác thủ công. |
| iPad · trang đầu | Có năm cột kết quả đánh số. Một số ô ngoài khoảng có màu đỏ, đánh giá dòng hiện `OK`, tổng đánh giá hiện `否`. | Ghi riêng giá trị, màu ô, đánh giá dòng và tổng đánh giá trước và sau khi nhập. Xác minh ai chọn từng kết quả và khi nào hệ thống tính lại. |
| iPad · trang sau | Số hạng mục nối tiếp trang trước. Có kết quả cặp `通/止` trong một cột, kết quả dạng chữ, ô gạch chéo và hàng dự phòng. | Đếm số trường thực sự cần nhập theo từng loại. Không nhân mặc định số hạng mục với năm, không dùng số cột mẫu làm vị trí đo. |

## Đếm trên ảnh

**Excel và Designer.** Đếm ngày 24/12/2026 trên bốn ảnh E7. Trong phần bảng Excel nhìn thấy trọn vẹn, 13 hạng mục chiếm 26 hàng. Trong phần danh sách trường nhìn rõ trên Designer có 6 nhóm liên tiếp, mỗi nhóm gồm 5 trường số và 1 trường chọn một giá trị. Đây là 36 trường hiển thị. Chưa biết bao nhiêu trường được sao chép, tự tạo hoặc phải cấu hình thủ công.

**iPad.** Đếm trên hai trang của một mẫu TEST. Mỗi cặp *hạng mục và cột mẫu* có nội dung được tính một lần ở cột giữa. Đếm riêng từng giá trị hiển thị trong cặp đó ở cột cuối. Loại trừ đánh giá dòng, tổng đánh giá, ô trống, phần gạch chéo và hàng dự phòng.

| Nhóm hạng mục | Cặp có kết quả | Giá trị hiển thị |
| --- | ---: | ---: |
| Trang 1 · 18 hạng mục, mỗi hạng mục đủ 5 cột | 90 | 90 |
| Trang 2 · 1 hạng mục có cặp `通/止` trong cả 5 cột | 5 | 10 |
| Trang 2 · 4 hạng mục có kết quả dạng chữ trong cả 5 cột | 20 | 20 |
| Trang 2 · 1 hạng mục chỉ có kết quả ở cột đầu | 1 | 1 |
| **Tổng cộng 24 hạng mục** | **116** | **121** |

Nếu chỉ nhân 24 với 5 sẽ được 120. Cách này đếm thừa 4 cặp không có kết quả và bỏ qua 5 giá trị thứ hai. Chưa biết giá trị nào do người dùng nhập, chọn hoặc được điền sẵn. Khi đo T3–T4, ghi riêng số thao tác nhập và số lần sửa.

**Kiểm tra màu trên trang 1.** Chỉ đối chiếu 17 hạng mục có cả khoảng Min–Max và 5 số đo. Theo số hiển thị, 6 giá trị dưới Min và 10 trên Max đều có nền đỏ. Trong 69 giá trị còn lại, 43 bằng một trong hai biên và 26 nằm giữa, không thấy nền đỏ. Loại một hạng mục thiếu khoảng hiển thị khỏi phép so sánh dù có ô đỏ. Chưa thể suy ra quy tắc làm tròn, cách tính đánh giá dòng hay quyết định phê duyệt.

## Phần có thể thử bằng bảng số

Dùng bản sao của `inspection-50.xlsx`, sheet `ChiTieu`. Hàng 5 là tiêu đề. B6:F55 chứa 50 hạng mục giả lập. Mỗi hạng mục chiếm một hàng trong bảng nguồn. **Chưa xác định đơn vị của “50 dòng” trong E2** nên chưa thể so thời gian thử với gần 60 phút.

| Mẫu công việc | Bảng nguồn của bài thử |
| --- | --- |
| Số khoanh tròn, ký hiệu và mô tả | B là mã giả lập duy nhất, C là tên. Chưa có quy tắc chuyển số trên mẫu thật thành mã hoặc vị trí. |
| Kích thước và hai sai lệch xếp dọc | D là danh nghĩa, E là sai lệch dưới, F là sai lệch trên. Đọc theo ý nghĩa và giữ dấu. Cả ba là số theo mm. |
| Khoảng Min–Max | Người thực hiện tính riêng Min = D + E và Max = D + F. Đáp án nằm ngoài workbook. |
| Thiết bị, kết quả theo mẫu, thông tin lô và phê duyệt | Ghi nhận việc cấu hình riêng nếu có. Các trường này nằm ngoài bảng nguồn năm cột. |

Ví dụ tổng hợp `CT-10` có danh nghĩa 8,00. Nếu trình bày trên hai hàng, sai lệch trên là −0,03 và dưới là −0,09. Trong bảng nguồn, E15 chứa −0,09 và F15 chứa −0,03. Khoảng đúng là 7,91 đến 7,97 mm. Với `CT-04`, cả hai sai lệch đều dương. `CT-04` và `CT-24` cùng thông số nhưng khác mã, cần giữ cả hai.

Các góc, ren, ký hiệu hình học, kiểm tra ngoại quan và cặp dưỡng cần quy tắc riêng. Không gán 0 cho ô trống, ép thành kích thước mm hoặc âm thầm bỏ hạng mục khi gặp mẫu hỗn hợp. P0 đề xuất chỉ nhận bảng số đúng cấu trúc. Chưa kiểm chứng import mẫu công việc hoặc bảo toàn lệnh Add-in.

## Đối chiếu dữ liệu giả lập

Ngày 24/12/2026, đọc giá trị gốc trong B6:F55 và tính bằng số thập phân trên hai bản sao trong bộ nhớ. Đối chiếu theo mã và thứ tự với đáp án cuối trang. File nguồn giữ nguyên SHA-256 sau phép kiểm tra.

| Phép kiểm tra | Kết quả |
| --- | --- |
| A · Tính từ bảng gốc | 50 mã đúng thứ tự, 100/100 giới hạn khớp. 30 cặp sai lệch trái dấu, 10 cặp có một số 0, 5 cặp cùng dương và 5 cặp cùng âm. |
| A · Tìm các bộ danh nghĩa và hai sai lệch giống nhau | CT-04 và CT-24 trùng thông số, CT-10 và CT-30 cũng vậy. Cả bốn mã đều khác nhau. |
| B · Đổi riêng F22 từ +0,20 xuống +0,15 mm | Chỉ Max của CT-17 đổi từ 10,20 xuống 10,15 mm. Min giữ ở 9,90 mm. 99 giới hạn còn lại và thứ tự 50 mã giữ nguyên. |

Đây là phép kiểm tra số học trước buổi quan sát. Chưa đo thời gian T0–T4, số lệnh đặt lại hay việc kế thừa cấu hình. Không dùng thời gian chạy phép tính làm baseline cho người thiết kế.

## Hai lượt độc lập · Proposed

Dùng môi trường thử được phép, không phát hành thật. Mỗi lượt có một phiếu riêng. Người quan sát giữ đáp án. Chỉ giao bảng nguồn và yêu cầu của lượt tương ứng cho người thực hiện.

### A · Tạo mới

1. **T0** — Từ 50 chỉ tiêu, chuẩn bị một biểu mẫu mới theo cách thường dùng. Giữ thứ tự, thể hiện đủ các giới hạn. Ghi thời gian dựng bố cục riêng với thời gian tính và nhập giới hạn.
2. **T1** — Đối chiếu 50 mã và 100 giới hạn. Ghi lỗi phát hiện lần đầu, thời gian sửa và bước phải quay lại.
3. **T2** — Nếu có môi trường thử, cấu hình như thường lệ. Đối chiếu một hạng mục có hai sai lệch âm, một hạng mục có hai sai lệch dương và CT-17. Ghi số trường dùng lại, số trường phải nhập lại và bản được chọn.

### B · Sửa một hạng mục

1. Trước T0, chuẩn bị độc lập một bản đã cấu hình đúng với bảng gốc và ghi lại giới hạn, lệnh, quan hệ phiên bản. Nếu chỉ có Excel, giới hạn lượt ở T1. Không tính thời gian dựng bản ban đầu vào lượt sửa.
2. **T0** — Trên bản sao, chỉ đổi sai lệch trên của `CT-17` từ +0,20 thành +0,15 mm. Trong bảng nguồn, đó là F22. Lưu riêng, giữ nguyên bản gốc.
3. **T1** — Min vẫn là 9,90 mm, Max đổi từ 10,20 thành 10,15 mm. Kiểm tra thứ tự, các trường còn lại và đủ 49 hạng mục khác theo bảng gốc.
4. **T2** — Tìm đúng bản sau sửa, đối chiếu giới hạn thực sự dùng ở trường nhập với giới hạn hiển thị. Ghi số lệnh đặt lại trên CT-17 và trên 49 hạng mục khác. Kiểm tra lịch sử [Revision](competitor-analysis.md) trước khi kết luận từ số ID.

### Đối chiếu cấu hình trước và sau lượt B

Nếu có môi trường thử, dùng file định nghĩa xuất từ Designer của mẫu giả lập. F22 chỉ là địa chỉ trong bảng nguồn. Tìm đúng trường đích theo hạng mục và cột mẫu. Ghi tên phiên bản phần mềm và [cách import](competitor-analysis.md#những-gì-cần-giữ-khi-sửa-dung-sai). So sánh ngay sau import **trước khi đặt lại lệnh**, rồi ghi riêng thời gian sửa nếu có.

| Điểm kiểm tra | Ghi trước và sau | Dấu hiệu cần điều tra |
| --- | --- | --- |
| CT-17 ở từng cột mẫu đang dùng | Max in trên mẫu, Min/Max nhập, ngưỡng bình thường đang bật, màu và thông báo | Max in đã đổi nhưng ngưỡng dự kiến vẫn là 10,20 hoặc các cột khác nhau. |
| CT-16 và CT-18 làm đối chứng | Kiểu trường, giới hạn, index và tham chiếu | Trường ngoài phạm vi sửa thay đổi. Mở rộng kiểm tra đủ 49 hạng mục trước khi kết luận toàn bộ cấu hình được giữ. |
| Định nghĩa | Bản đang mở, đường import, lựa chọn đánh số lại và lịch sử | Ghi riêng trường hợp không xem được lịch sử. Nếu dừng trước phát hành, chưa kết luận đã tạo Revision. |

### Nhập thử ở cả hai lượt

Từ T3 đến T4, nếu được phép, thử lần lượt 10,15 và 10,16 mm trên cùng một trường CT-17 ở từng bản. Ghi phản ứng trước khi đổi giá trị. 10,16 nằm trong khoảng cũ và vượt Max mới. 10,15 đúng bằng Max mới, cần quan sát cách xử lý biên. Không suy ra quy tắc phê duyệt từ màu ô. Cảnh báo mã lặp BR-02 chỉ liên quan tới xuất bảng.

Nếu chỉ thử CT-17, báo cáo là thử một hạng mục. Nếu không có môi trường thử, ghi “chưa quan sát” ở từng mốc còn thiếu. Không dùng lượt A làm đối chứng cho B.

<details>
<summary>Đáp án dành cho người quan sát · 50 cặp giới hạn gốc</summary>

Đơn vị mm. Dùng cho lượt A và bản đầu lượt B. Sau khi sửa, chỉ Max của CT-17 thay đổi. Bộ này có mã duy nhất. Các tình huống cố ý lặp mã hoặc thiếu dữ liệu trong [Bài 05](../01-learning/testing-and-git.md) dùng dữ liệu riêng.

| Mã | Min | Max |
| --- | ---: | ---: |
| CT-01 | 80,20 | 80,60 |
| CT-02 | 41,90 | 42,15 |
| CT-03 | 11,95 | 12,00 |
| CT-04 | 8,12 | 8,18 |
| CT-05 | 11,50 | 11,75 |
| CT-06 | 6,17 | 6,33 |
| CT-07 | 3,15 | 3,35 |
| CT-08 | 3,85 | 4,05 |
| CT-09 | 55,90 | 56,10 |
| CT-10 | 7,91 | 7,97 |
| CT-11 | 96,30 | 96,70 |
| CT-12 | 48,40 | 48,65 |
| CT-13 | 17,95 | 18,00 |
| CT-14 | 12,12 | 12,18 |
| CT-15 | 14,00 | 14,25 |
| CT-16 | 15,67 | 15,83 |
| CT-17 | 9,90 | 10,20 |
| CT-18 | 5,35 | 5,55 |
| CT-19 | 72,40 | 72,60 |
| CT-20 | 11,91 | 11,97 |
| CT-21 | 111,80 | 112,20 |
| CT-22 | 53,90 | 54,15 |
| CT-23 | 14,95 | 15,00 |
| CT-24 | 8,12 | 8,18 |
| CT-25 | 12,50 | 12,75 |
| CT-26 | 8,67 | 8,83 |
| CT-27 | 4,45 | 4,65 |
| CT-28 | 6,10 | 6,30 |
| CT-29 | 88,65 | 88,85 |
| CT-30 | 7,91 | 7,97 |
| CT-31 | 125,30 | 125,70 |
| CT-32 | 62,15 | 62,40 |
| CT-33 | 24,45 | 24,50 |
| CT-34 | 10,12 | 10,18 |
| CT-35 | 17,00 | 17,25 |
| CT-36 | 18,42 | 18,58 |
| CT-37 | 9,20 | 9,40 |
| CT-38 | 6,85 | 7,05 |
| CT-39 | 95,40 | 95,60 |
| CT-40 | 9,91 | 9,97 |
| CT-41 | 149,80 | 150,20 |
| CT-42 | 80,40 | 80,65 |
| CT-43 | 24,95 | 25,00 |
| CT-44 | 14,12 | 14,18 |
| CT-45 | 20,75 | 21,00 |
| CT-46 | 20,17 | 20,33 |
| CT-47 | 13,45 | 13,65 |
| CT-48 | 7,95 | 8,15 |
| CT-49 | 120,40 | 120,60 |
| CT-50 | 13,91 | 13,97 |

</details>
