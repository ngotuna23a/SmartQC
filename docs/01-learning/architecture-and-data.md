# Bài 04 · Kiến trúc và dữ liệu

[Learning Roadmap](README.md) · [Bài 03](clean-code-solid.md) · [Phạm vi MVP](../02-product/mvp-scope.md)

**Một kết quả đo 10,18 mm đã được ghi hôm qua. Hôm nay Max đổi từ 10,20 xuống 10,15 mm. Khi mở lại lần kiểm tra cũ, cần hiển thị giới hạn nào?**

Bài học dùng hai góc nhìn. C4 xác định người tương tác với SmartQC trong P0. ERD minh họa cách giữ lịch sử nếu sau này cần quản lý phiên bản và nhập kết quả. Cả hai sơ đồ đều là đề xuất học tập. Dự án chưa chốt kiến trúc hoặc tạo database.

## 1. C4 System Context · Phạm vi P0

![Người thiết kế gửi bảng Excel cho SmartQC và nhận kết quả kiểm tra](maps/p0-context.svg)

Theo [hướng dẫn C4 System Context](https://c4model.com/diagrams/system-context), ở cấp này ta quan tâm đến người dùng và các hệ thống có tương tác trực tiếp. Có thể đọc sơ đồ bằng ba câu hỏi.

| Câu hỏi | Trả lời theo P0 đề xuất |
| --- | --- |
| Ai bắt đầu? | Người thiết kế QC chọn một file .xlsx theo mẫu, một sheet, đơn vị mm. |
| SmartQC làm gì? | Kiểm tra dữ liệu, tính Min/Max và hiển thị Preview. Lỗi chặn xuất. Cảnh báo đơn thuần vẫn cho phép xuất file riêng. |
| Trách nhiệm kết thúc ở đâu? | Người thiết kế nhận file mới và tự thực hiện bước cấu hình tiếp theo. File gốc được giữ nguyên. |

File .xlsx là dữ liệu trao đổi. Chưa có yêu cầu SmartQC điều khiển Excel hoặc gọi trực tiếp ConMas Designer. Vì vậy sơ đồ chưa có hai kết nối đó. Khả năng dùng file xuất trong Designer vẫn cần thử. Cũng chưa có căn cứ để đưa máy chủ, API hay SQL Server vào thiết kế.

## 2. Từ một mẫu đến nhiều lần kiểm tra

Dùng lại thay đổi CT-17 của [Bài 01](top-down.md). Giả sử mỗi lần kiểm tra dùng đúng một phiên bản đã phát hành và các giới hạn của phiên bản này được giữ nguyên. Các ID dưới đây là dữ liệu tổng hợp.

| Mẫu | Revision | Lần kiểm tra | Chỉ tiêu | Min–Max (mm) | Số đo (mm) | Đối chiếu |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | R1 | 101 | CT-17 | 9,90–10,20 | 10,18 | Trong khoảng R1 |
| F1 | R2 | 102 | CT-17 | 9,90–10,15 | 10,18 | Vượt Max của R2 0,03 mm |

Khi mở lần 101, cần hiển thị **Max 10,20 mm**. Nếu chỉ lưu F1 rồi tìm Revision mới nhất, lần 101 sẽ bị đối chiếu nhầm với R2. Lỗi này xảy ra dù phép tính giới hạn trong [Bài 03](clean-code-solid.md) hoàn toàn đúng.

Đây là ví dụ truy xuất lịch sử. Quy trình đánh giá OK/NG thực tế còn cần người có chuyên môn xác nhận. [Nghiên cứu i-Reporter](../02-product/competitor-analysis.md) ghi nhận nhiều ID có thể thuộc cùng lịch sử. Cấu trúc dưới đây do bài học đề xuất riêng cho SmartQC.

## 3. ERD · Mô hình giả định ngoài P0

![Form có các FormRevision. Mỗi lần kiểm tra và từng dòng chỉ tiêu cùng trỏ tới một Revision. Measurement liên kết cả hai.](maps/revision-erd.svg)

Đọc số ở đầu nối sát thực thể cần đếm. Ví dụ, một Form có thể chưa có Revision nào hoặc có nhiều Revision. Mỗi FormRevision thuộc đúng một Form. Mô hình chỉ xét Revision đã phát hành, mỗi bản có ít nhất một dòng.

| Thực thể | Khóa chính đề xuất | Ý nghĩa |
| --- | --- | --- |
| Form | `FormId` | Nhận diện mẫu xuyên suốt các lần sửa. |
| FormRevision | `RevisionId` | Chốt một phiên bản của mẫu. Cặp `(FormId, RevisionNo)` phải duy nhất. |
| RevisionItem | `(RevisionId, ItemNo)` | Nhận diện dòng trong một phiên bản, giữ mã, danh nghĩa và hai sai lệch. |
| Inspection | `(RevisionId, InspectionNo)` | Nhận diện một lần kiểm tra thuộc phiên bản cụ thể. |
| Measurement | `(RevisionId, InspectionNo, ItemNo)` | Giữ một giá trị đo cho một dòng trong lần kiểm tra ấy. |

**Vì sao không lấy mã CT-17 làm khóa?** Theo [AC-10 đến AC-13](../02-product/mvp-scope.md), hai dòng cùng mã vẫn có thể cùng tồn tại. Ví dụ, R1 có ItemNo 8 và 12 đều mang mã CT-17. Chỉ dùng mã để lưu kết quả có thể khiến hai số đo ghi đè nhau. ItemNo chỉ có ý nghĩa trong một Revision. Không dùng số thứ tự dòng để tự động ghép hai Revision sau khi đổi bố cục.

**Vì sao Measurement cần hai khóa ngoại ghép?** Một khóa ngoại kiểm tra cả nhóm giá trị cùng lúc.

- `(RevisionId, InspectionNo)` phải trỏ tới một Inspection có thật.
- `(RevisionId, ItemNo)` phải trỏ tới một RevisionItem có thật.

Hai khóa cùng dùng RevisionId. Giả sử R1 có lần 101, còn dòng 25 chỉ xuất hiện từ R2. Kết quả `(R1, 101, 25)` bị từ chối vì R1 không có dòng 25. Chỉ kiểm tra riêng rằng “có lần 101” và “có dòng 25” sẽ bỏ sót lỗi này.

## 4. Kiểm tra thiết kế bằng tình huống nhỏ

Giả sử R1 có các dòng 8 và 12, R2 có các dòng 8 và 25. Trong bộ ví dụ này, R1 có lần 101 và R2 có lần 102. Đọc các dòng theo thứ tự, bắt đầu với danh sách kết quả trống.

| Thao tác | Kết quả mong đợi | Lý do |
| --- | --- | --- |
| Thêm `(R1, 101, 8)` | Chấp nhận | Cả hai khóa ngoại đều khớp. |
| Thêm `(R1, 101, 12)` | Chấp nhận | Hai dòng khác nhau dù cùng mã CT-17. |
| Thêm lại `(R1, 101, 8)` | Từ chối | Trùng khóa chính theo giả định mỗi dòng chỉ đo một lần. |
| Thêm `(R1, 101, 25)` | Từ chối | Dòng 25 không thuộc R1. |
| Thêm `(R2, 101, 8)` | Từ chối | Không có lần 101 trên R2 trong bộ ví dụ. |
| Thêm `(R2, 102, 25)` | Chấp nhận | Cả dòng và lần kiểm tra đều thuộc R2. |

Khóa ngoại giúp giữ đúng liên kết. Muốn giữ lịch sử còn cần bảo vệ nội dung đã phát hành, ngăn sửa hoặc xóa dữ liệu mà kết quả cũ phụ thuộc vào. Ví dụ này giả định đơn vị mm và quy tắc tính cố định. Nếu cách tính hoặc làm tròn thay đổi, cần xem xét lưu giới hạn đã chốt hoặc phiên bản quy tắc để tái hiện kết quả cũ.

## 5. Bài tự làm

Người kiểm tra cần đo cùng một dòng ba lần trong một lần kiểm tra. Họ muốn xem đủ cả ba giá trị và biết số nào được ghi trước.

1. Chỉ ra giả định nào của Measurement không còn đúng. Dùng bộ số liệu ở mục 4 để minh họa một thao tác bị từ chối.
2. Đề xuất thay đổi khóa tối thiểu để giữ được ba số đo. Viết một ví dụ hợp lệ, một ví dụ trùng và một ví dụ tham chiếu sai Revision.
3. Giải thích liệu yêu cầu này có thay đổi C4 của P0 hay thuộc giai đoạn [Paperless Inspection](../04-management/roadmap.md).

**Bằng chứng để mentor review** gồm mô hình đã chú thích, ba ví dụ kèm kết quả mong đợi và câu hỏi cần xác minh về đo lặp. Chỉ cân nhắc thiết kế lưu trữ thực tế sau khi xác nhận nhu cầu bảo toàn lịch sử và phạm vi triển khai.
