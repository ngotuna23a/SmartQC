# SmartQC

**Hệ thống hỗ trợ thiết kế, kiểm tra và quản lý phiên bản biểu mẫu kiểm tra chất lượng thông minh**

*Intelligent Inspection Form Design, Validation and Version Management System*

**Project Initialization & Problem Validation · In Progress** — Dự án cá nhân đang xác minh vấn đề. Chưa có ứng dụng để chạy. Mục tiêu review đầu tiên là xác định bước nào tốn thời gian nhất và liệu một bảng Excel đã kiểm tra có giúp giảm công việc tiếp theo hay không.

## Mục lục

| Bối cảnh | Hướng giải quyết | Kế hoạch | Đánh giá |
| --- | --- | --- | --- |
| [1. Tổng quan](#1-project-overview) | [5. Người dùng](#5-target-users) | [9. MVP](#9-proposed-mvp-scope) | [13. Chỉ số](#13-success-metrics) |
| [2. Bối cảnh](#2-background) | [6. Quy trình](#6-current-workflow) | [10. Nghiên cứu và học tập](#10-research-and-learning) | [14. Rủi ro](#14-risks-and-limitations) |
| [3. Vấn đề](#3-problem-statement) | [7. Giải pháp](#7-proposed-solution) | [11. Công nghệ](#11-proposed-technology-stack) | [15. Tiến độ](#15-current-progress) |
| [4. Bằng chứng](#4-evidence-from-user-research) | [8. Khác biệt](#8-product-differentiation) | [12. Lộ trình](#12-development-roadmap) | [16. Câu hỏi cho mentor](#16-open-questions-for-mentor) |

## 1. Project Overview

SmartQC hướng đến người chuẩn bị biểu mẫu QC trong sản xuất. Câu hỏi đầu tiên là liệu có thể giảm thao tác lặp và phát hiện lỗi ngay trên bảng chỉ tiêu trước khi chuyển sang công cụ cấu hình hay không.

## 2. Background

Trong quy trình được mô tả, Excel dùng để thiết kế biểu mẫu, Excel Add-in dùng để thiết lập trường và lệnh, còn ConMas Designer dùng để cấu hình và phát hành. Một thay đổi nhỏ có thể khiến người thiết kế phải kiểm tra lại nhiều dòng.

## 3. Problem Statement

Người thiết kế mất thời gian dựng bảng và đặt lệnh, có lúc phải làm lại vì thiếu dữ liệu. Sau khi sửa mẫu, họ còn phải tìm đúng bản hoàn chỉnh. [Ba giả thuyết và dấu hiệu bác bỏ](docs/02-product/problem-statement.md) giúp xác định phần nào đáng tự động hóa.

## 4. Evidence from User Research

| Bằng chứng từ một người dùng | Mức độ chắc chắn |
| --- | --- |
| Thiết kế Excel và đặt lệnh Add-in tốn thời gian nhất. | Nhận xét cá nhân, chưa đo từng bước. |
| Gần 60 phút cho 50 dòng gồm cả chuẩn bị biểu mẫu và nhập kết quả. | Thời gian tự báo cáo, chưa có số đo riêng cho từng công đoạn. |
| 100 dòng mất khoảng 90 phút. | Ước tính của người dùng. |
| Khó nhận ra bản hoàn chỉnh giữa nhiều ID và gặp khó khăn về ngôn ngữ. | Trải nghiệm trong môi trường cụ thể. |
| [Hai trang iPad ở chế độ TEST](docs/02-product/form-walkthrough.md#đếm-trên-ảnh) có 24 hạng mục và 121 giá trị hiển thị. | Chưa biết số lần nhập tay hoặc đơn vị của “50 dòng” trong ước tính thời gian. |

[Chi tiết phỏng vấn và cách đo lại](docs/02-product/user-research.md). Chưa đủ dữ liệu để suy rộng ra thị trường.

## 5. Target Users

Ưu tiên người trực tiếp thiết kế và cấu hình biểu mẫu QC trên Excel. Người duyệt mẫu và nhân viên nhập kết quả trên tablet là các nhóm cần phỏng vấn thêm nếu mở rộng phạm vi.

## 6. Current Workflow

1. Thiết kế bảng trên Excel và đặt trường, lệnh bằng Add-in.
2. Cấu hình trong ConMas Designer rồi phát hành.
3. Nhân viên nhập kết quả kiểm tra trên iPad.
4. Đánh giá và tổng hợp kết quả.

Cần đo riêng thời gian chuẩn bị ở bước 1, công sức chuyển tiếp ở bước 2 và nhập liệu tại bước 3.

## 7. Proposed Solution

Thử đọc bảng chỉ tiêu, báo vị trí dữ liệu thiếu hoặc trùng, tính Min/Max theo sai lệch có dấu và cho xem trước khi xuất ra file Excel mới. Người thiết kế kiểm tra kết quả và quyết định bước tiếp theo.

## 8. Product Differentiation

Giả thuyết cần thử là phản hồi bằng tiếng Việt ngay tại dòng sai và tính giới hạn cho cả bảng có thể giảm số lần sửa sau khi chuyển sang Designer. i-Reporter đã có Revision và quy trình import lại. Cần so sánh với cách sử dụng đúng các chức năng này trước khi đầu tư vào quản lý phiên bản. [Đối chiếu 11 giải pháp và nguồn chính thức](docs/02-product/competitor-analysis.md).

## 9. Proposed MVP Scope

| Mức | Đề xuất |
| --- | --- |
| P0 | Một mẫu .xlsx cố định, một sheet, đơn vị mm. Kiểm tra dữ liệu, tính Min/Max, Preview tiếng Việt và xuất file mới. |
| P1 | Cấu hình hàng loạt, Master Template và đối chiếu thay đổi để tái sử dụng cấu hình. |
| P2 | Nhiều bố cục, phát hiện mẫu trùng, cập nhật từng phần và quản lý phiên bản đầy đủ. |

Chỉ P0 được đề nghị cho lần thử đầu. [User Stories, Business Rules và Acceptance Criteria](docs/02-product/mvp-scope.md) đang chờ review.

## 10. Research and Learning

[Learning Roadmap](docs/01-learning/README.md) kết nối năm bài học trên cùng một biểu mẫu QC.

1. [Top-down và XMind](docs/01-learning/top-down.md) phân tích việc sửa một dòng trong bảng 50 dòng.
2. [Requirements Engineering](docs/01-learning/requirements-engineering.md) dùng tình huống hai dòng cùng mã để review US-01 theo INVEST.
3. [Clean Code và SOLID](docs/01-learning/clean-code-solid.md) tách phép tính Min/Max khỏi việc đọc, ghi Excel và đối chiếu các trường hợp biên của BR-03.
4. [Kiến trúc và dữ liệu](docs/01-learning/architecture-and-data.md) minh họa C4 System Context của P0 và ERD giả định cho bài toán lưu lịch sử ngoài P0.
5. [Testing Strategy và Git Workflow](docs/01-learning/testing-and-git.md) đối chiếu 13 tiêu chí nghiệm thu với test case dự kiến và hướng dẫn review một diff thực tế.

## 11. Proposed Technology Stack

| Lựa chọn đang cân nhắc | Tiêu chí quyết định |
| --- | --- |
| C#, .NET, ASP.NET Core | Có cần dịch vụ web hay chỉ xử lý file local? |
| Open XML SDK hoặc ClosedXML | So sánh độ kiểm soát định dạng, công sức xử lý và độ chính xác khi đọc lại. |
| ASP.NET Core MVC hoặc React/TypeScript | Cân đối độ phức tạp của Preview và chi phí duy trì frontend riêng. |
| Entity Framework Core và SQL Server | Chỉ đánh giá khi cần lưu lịch sử hoặc chia sẻ dữ liệu. |
| PWA/IndexedDB, Python | Xem xét sau khi xác nhận nhu cầu offline hoặc thử nghiệm AI. |

Chưa chọn kiến trúc, framework hay dependency.

## 12. Development Roadmap

Sau Problem Validation, Phase 1 tập trung vào Smart Inspection Form Designer. Phase 2 nghiên cứu Paperless Inspection. Phase 3 đánh giá AI Engineering cho các tình huống quy tắc xác định chưa xử lý tốt. [Điều kiện chuyển giai đoạn](docs/04-management/roadmap.md).

## 13. Success Metrics

Đã chuẩn bị [hai lượt tạo mới và sửa mẫu](docs/02-product/form-walkthrough.md) với 50 hạng mục giả lập. Mốc gần 60 phút gồm cả chuẩn bị và nhập kết quả. Chưa có baseline riêng cho P0. Mục tiêu **15–20 phút cho 50 dòng** vẫn là đề xuất, cần xác định phạm vi đo. [Phiếu quan sát](docs/02-product/user-research.md#observation-sheet) tách thời gian chuẩn bị bảng, cấu hình, bàn giao và nhập kết quả. Theo dõi thêm lỗi bỏ sót, vòng sửa, số dòng phải cấu hình lại và số mẫu độc lập tạo ngoài ý muốn.

## 14. Risks and Limitations

- Nếu phần lớn thời gian nằm ở lệnh Add-in, chỉ kiểm tra bảng Excel có thể tiết kiệm rất ít công sức.
- File xuất có thể không tương thích với Designer. Số ID tăng có thể phản ánh lịch sử Revision hợp lệ.
- Hiểu sai dấu, đơn vị hoặc quy tắc làm tròn có thể làm sai giới hạn. Cần đáp án độc lập và người có chuyên môn đối chiếu. AI không tự quyết định kết quả QC quan trọng.

## 15. Current Progress

Đã có tài liệu nghiên cứu ban đầu và dự thảo phạm vi. Chưa chốt MVP, triển khai tính năng hoặc kiểm chứng KPI. Xem [tiến độ và quy ước trạng thái](PROGRESS.md) cùng [bàn giao](HANDOFF.md).

## 16. Open Questions for Mentor

1. Nên chọn tạo mới hay sửa một mẫu hiện có làm tác vụ đo đầu tiên?
2. Bảng Excel đã kiểm tra có đủ giá trị nếu vẫn phải đặt lệnh Add-in thủ công?
3. Nên yêu cầu bằng chứng nào về Revision và cấu hình bị mất trước khi ưu tiên Version Management?
4. Với quy ước dung sai dự thảo, còn trường hợp biên nào phải đưa vào P0?
