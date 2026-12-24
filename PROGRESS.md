# Tiến độ SmartQC

**24/12/2026 · Project Initialization & Problem Validation** · [Tổng quan](README.md) · [Bàn giao](HANDOFF.md)

Proposed là đề xuất chờ quyết định. In Progress là đang thực hiện. Implemented nghĩa là đã có đầu ra cụ thể. Verified yêu cầu kết quả đối chiếu với tiêu chí và phạm vi rõ ràng. Trạng thái tài liệu độc lập với trạng thái tính năng.

| Hạng mục | Trạng thái | Bằng chứng và giới hạn |
| --- | --- | --- |
| Khởi tạo tài liệu | Implemented | [PR #1](https://github.com/ngotuna23a/SmartQC/pull/1) đã merge tài liệu nghiên cứu và Bài 01–04 vào `main` tại `d64e39b`. |
| Tài liệu Bài 01 | Implemented | [Top-down và XMind](docs/01-learning/top-down.md) có ví dụ tổng hợp và bài tự làm. Chưa có bằng chứng hoàn thành của người học hoặc kết quả quan sát. |
| Tài liệu Bài 02 | Implemented | [Requirements Engineering](docs/01-learning/requirements-engineering.md) có ví dụ INVEST cho US-01 và bài tự làm US-02. Chưa ghi nhận hoàn thành bài tập. |
| Tài liệu Bài 03 | Implemented | [Clean Code và SOLID](docs/01-learning/clean-code-solid.md) có hai ví dụ pseudocode và năm tình huống kiểm tra. Chưa có bài làm của người học hoặc Unit Test sản phẩm. |
| Tài liệu Bài 04 | Implemented | [Kiến trúc và dữ liệu](docs/01-learning/architecture-and-data.md) có C4 Context đề xuất và ERD học tập ngoài P0. Chưa xác nhận yêu cầu đo lặp hoặc thiết kế lưu trữ. |
| Tài liệu Bài 05 | Implemented | [Testing Strategy và Git Workflow](docs/01-learning/testing-and-git.md) có 13 test case dự kiến, bài mẫu regression và ví dụ Git. Chưa chạy test sản phẩm. |
| Xác thực vấn đề | In Progress | [E1–E7](docs/02-product/user-research.md) gồm lời kể của một người và bốn ảnh công việc. Chưa xác định đơn vị đếm trong E2 hay cách nhận diện vị trí đo. |
| Dữ liệu cho hai lượt A và B | Verified | [Đối chiếu bảng giả lập](docs/02-product/form-walkthrough.md#đối-chiếu-dữ-liệu-giả-lập) khớp 100/100 giới hạn gốc. Đổi F22 trong bộ nhớ chỉ làm đổi Max của CT-17. Chưa đo thời gian hay thử trên Designer và iPad. |
| Đối chiếu Revision và trường số | Verified | [Tài liệu hãng](docs/02-product/competitor-analysis.md#những-gì-cần-giữ-khi-sửa-dung-sai) mô tả đường import, nơi lưu cấu hình và hai loại giới hạn. Chưa thử trên Designer. |
| Nguyên nhân phải làm lại | In Progress | [H1–H3](docs/02-product/problem-statement.md) cần được kiểm tra trên tác vụ thực tế với dữ liệu tổng hợp. |
| Phạm vi thử nghiệm | Proposed | [3 User Stories, 4 Business Rules và 13 Acceptance Criteria](docs/02-product/mvp-scope.md) đang được review. AC-10 đến AC-13 phân biệt cảnh báo mã lặp với lỗi chặn xuất. Chưa chạy test sản phẩm. |
| Công nghệ và triển khai | Proposed | Chưa duyệt stack, kiến trúc hoặc phát triển ứng dụng. |

## Mốc tiếp theo

Dùng [phiếu quan sát](docs/02-product/user-research.md#observation-sheet) cho hai lượt tạo mới và sửa mẫu. Ghi riêng số hạng mục, số hàng Excel, số ô nhập, thời gian cho P0, số vòng sửa và quan hệ giữa các Revision. Xác minh cách phân biệt vị trí đo trên mẫu hiện tại.
