# Đối chiếu giải pháp hiện có

**In Progress · 23/12/2026** · [Tổng quan](../../README.md) · [Tình huống E5](user-research.md)

Câu hỏi nghiên cứu là người thiết kế có thể sửa một bảng Excel, kiểm tra các giới hạn và giữ cấu hình còn hợp lệ bằng cách nào. Bảng dưới ghi nhận nội dung tài liệu của nhà cung cấp. Chưa chạy thử sản phẩm hoặc so sánh hiệu năng.

## Cách đọc bằng chứng

| Trạng thái | Cách sử dụng |
| --- | --- |
| Confirmed | Nguồn chính thức mô tả rõ thao tác nêu trong ô tương ứng. |
| Partially supported | Có bằng chứng cho một phần yêu cầu, cần ghi phần còn thiếu. |
| Not supported | Có xác nhận rõ về giới hạn trong phiên bản và điều kiện cụ thể. |
| Not verified | Chưa có đủ bằng chứng để kết luận. |
| Proposed | Ý tưởng hoặc kịch bản dự kiến đánh giá. |

## ConMas i-Reporter và hiện tượng nhiều ID

- **Confirmed** — [Giải thích Revision của hãng](https://help.i-reporter.jp/knowledge/%E5%B8%B3%E7%A5%A8%E3%81%AE%E3%83%AA%E3%83%93%E3%82%B8%E3%83%A7%E3%83%B3%E7%AE%A1%E7%90%86%E3%81%A8%E3%81%AF) mô tả lịch sử định nghĩa và ID tương ứng. Ví dụ của hãng cho thấy cùng một định nghĩa qua hai Revision có thể mang hai ID khác nhau.
- **Confirmed** — [Hướng dẫn xuất và import lại Excel](https://manuals.i-reporter.jp/create-a-form/setup-a-form/modifyingexcelform_output_reuptake) mô tả việc mở định nghĩa hiện có, import lại file định nghĩa Excel đã chỉnh sửa, lưu và phát hành để cập nhật Revision. Thay đổi sheet có thể ảnh hưởng các tham chiếu.
- **Not verified** — Chưa rõ người được phỏng vấn dùng file đã xuất từ Designer hay bảng gốc, chọn tạo mới hay cập nhật, và những thiết lập nào bị mất. Chỉ đếm ID chưa đủ để kết luận có mẫu trùng.

### Những gì cần giữ khi sửa dung sai

**Confirmed theo tài liệu hãng** · [Xuất và import lại định nghĩa Excel](https://manuals.i-reporter.jp/create-a-form/setup-a-form/modifyingexcelform_output_reuptake) phân biệt hai cách dùng cùng lệnh `EXCELファイルから作成する`. Khi chưa mở định nghĩa, lệnh trong mục tạo mới sẽ tạo định nghĩa mới. Để cập nhật, mở đúng định nghĩa rồi dùng lệnh trong tab `帳票定義情報設定`. Vì vậy cần ghi cả trạng thái trước khi bấm lệnh.

| Thành phần | Hãng mô tả | Cách kiểm tra ở lượt sửa |
| --- | --- | --- |
| `ExcelOutputSetting` | Sheet lưu cấu hình định nghĩa dưới dạng XML. | Giữ nguyên tên và nội dung, không xóa sheet. Giữ nguyên bố cục trong lượt chỉ sửa dung sai. |
| Comment của ô | Chứa thông tin trường (cluster). | Kiểm tra comment còn ở đúng ô và đối chiếu cấu hình sau import. Chỉ nhìn bố cục chưa đủ. |
| Cluster index | Đánh số theo sheet. Khi import lại có tùy chọn đánh số lại, có thể ảnh hưởng tích hợp và thứ tự xuất CSV. | Ghi lựa chọn và đối chiếu trường theo sheet, hạng mục và cột mẫu. Index thay đổi chưa chứng minh mất lệnh. |

**Confirmed theo [hướng dẫn trường số](https://manuals.i-reporter.jp/clustertype_settingprocedure/clustertype_settingprocedure/inputnumeric)** · Designer tách giới hạn nhập khỏi ngưỡng bình thường dùng cho màu nền và thông báo. Khi bật cả hai ngưỡng, điều kiện là `Min nhập ≤ Min bình thường < Max bình thường ≤ Max nhập`. [AC-05](mvp-scope.md) cho phép tính ra Min bằng Max trong bảng nguồn. Không thể gán trực tiếp cặp bằng nhau cho cả hai ngưỡng bình thường theo điều kiện này.

**Not verified trên mẫu công việc** · Ảnh Excel E7 có tab `ExcelOutputSetting`, phù hợp với mô tả file xuất từ Designer. Chưa kiểm tra nội dung file, phiên bản đang dùng hoặc đường import thực tế. Bảng một sheet của P0 chỉ dùng để đối chiếu số liệu. Thử [lượt B](form-walkthrough.md#b--sửa-một-hạng-mục) trên định nghĩa giả lập riêng trước khi đánh giá khả năng giữ cấu hình.

## Các hướng đối chiếu khác

Mỗi liên kết dẫn tới nguồn cho riêng cột **Confirmed**. Cột cuối là câu hỏi **Not verified**. Việc dùng Excel làm nguồn dữ liệu chưa chứng minh khả năng giữ bố cục hay lệnh Add-in.

| Giải pháp và nguồn | Confirmed theo tài liệu | Not verified cho bài toán SmartQC |
| --- | --- | --- |
| [XC-Gate](https://product.technotree.com/xc-gate/) | Chuyển biểu mẫu Excel thành màn hình web để nhập liệu. | Khi chèn dòng, cấu hình của dòng cũ được giữ thế nào? |
| [Kaminashi Report](https://corp.kaminashi.jp/business) | Dựng ứng dụng cho checklist hiện trường bằng công cụ no-code. | Có thể cấu hình dung sai cho nhiều dòng cùng lúc không? |
| [SafetyCulture](https://safetydocs.safetyculture.com/integration-guide-converting-safetydocs-word-documents-into-safetyculture/) | Có hướng dẫn chuyển nội dung tài liệu Word của SafetyDocs thành checklist số. | Có thể giữ liên kết với dòng Excel khi sửa mẫu không? |
| [Microsoft Power Apps](https://learn.microsoft.com/power-apps/maker/canvas-apps/get-started-create-from-data) | Tạo canvas app từ dữ liệu Excel. | Cần tùy biến bao nhiêu để phát hiện lỗi trước khi bàn giao? |
| [Google AppSheet](https://support.google.com/appsheet/answer/10106311?hl=en-SG) | Dùng dữ liệu từ file .xlsx trên Office 365 hoặc SharePoint. | Khi thay đổi cấu trúc bảng, quy tắc nào cần đặt lại? |
| [DEHA QC](https://deha-soft.com/san-pham/deha-qc-phan-mem-quan-ly-chat-luong/) | Quản lý tiêu chuẩn và kết quả kiểm tra theo công đoạn, theo lô. | Thay đổi tiêu chuẩn ảnh hưởng mẫu đang dùng ra sao? |
| [Viindoo 17.0](https://viindoo.com/documentation/17.0/vi/applications/supply-chain/quality-management/how-to-integrate-quality-control-with-transfers.html) | Tích hợp kiểm soát chất lượng với phiếu dịch chuyển kho. | Có thể tái sử dụng chỉ tiêu từ bảng nguồn đến đâu? |
| [Quasoft QMS](https://www.quasoft.vn/qms-quan-ly-chat-luong-checksheet/) | Ghi dữ liệu đo vào phiếu và cảnh báo vượt ngưỡng. | Cách thiết lập và soát lỗi ngưỡng trước khi đo là gì? |
| [MISA AMIS Sản xuất](https://helpamis.misa.vn/amis-san-xuat/kb/danh-muc-tieu-chi-chat-luong/) | Thiết lập danh mục tiêu chí chất lượng. | Có thể đối chiếu thay đổi giữa hai lần nhập danh mục không? |
| [Inspectorio QRM](https://docs.inspectorio.com/qrm/) | Mô tả Critical Quality Points, rủi ro và cách kiểm tra. | Có cơ chế đối chiếu từng dòng giữa hai phiên bản biểu mẫu không? |

## Thứ tự đánh giá · Proposed

Ưu tiên so sánh Excel hiện có, quy trình Revision của i-Reporter và XC-Gate trên cùng tác vụ. Thử 50 dòng, sửa một dung sai, thêm một chỉ tiêu và cố ý lặp một mã. Ghi phiên bản, quyền, thao tác thủ công, lỗi phát hiện và cấu hình phải làm lại theo [cách đo](user-research.md). Chưa có căn cứ để xếp hạng sản phẩm hay tuyên bố lợi thế cạnh tranh.
