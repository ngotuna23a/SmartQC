# Bàn giao SmartQC

**23/12/2026 · Project Initialization & Problem Validation**

Bắt đầu từ [README](README.md) và [tiến độ](PROGRESS.md). Mục tiêu hiện tại là xác định thao tác đáng cải tiến trước khi chọn công nghệ.

## Trạng thái khi chuẩn bị review

- Bài 01 tiếp tục trên `docs/project-initialization` cùng bộ tài liệu khởi tạo tại `9c9cf7f`. Kiểm tra lại branch, HEAD, diff và file untracked trước khi tiếp tục.
- Tài liệu hiện gồm hướng dẫn làm việc, tổng quan, nghiên cứu, phạm vi đề xuất, lộ trình học và quản lý tiến độ. Chưa có ứng dụng, database hoặc test suite.
- Từ ServicePass, kế thừa cách chia nhỏ vấn đề, ghi nguồn, nối User Story với Business Rule và Acceptance Criterion, tách bằng chứng kiểm thử khỏi kế hoạch. Không áp dụng nghiệp vụ, dữ liệu khảo sát, thiết kế hoặc thời hạn của dự án đó.

## Thứ tự tiếp tục

Bắt đầu với [Bài 01](docs/01-learning/top-down.md). Người học tự phân tích biến thể đổi vị trí CT-17. Dùng các câu hỏi trong [nguồn XMind](docs/01-learning/maps/top-down.md) để chuẩn bị buổi quan sát. Các mốc T0–T3 là đề xuất, chưa có kết quả đo.

1. Đọc [E1–E6 và kịch bản quan sát](docs/02-product/user-research.md). Hỏi rõ “nhập liệu và kiểm tra” dùng để mô tả thiết kế mẫu hay nhập kết quả.
2. Đối chiếu [quy trình Revision](docs/02-product/competitor-analysis.md) với cách người dùng sửa một dòng. Ghi thao tác, quan hệ lịch sử và cấu hình bị mất nếu có.
3. Review [BR-01 đến BR-04](docs/02-product/mvp-scope.md) với người có chuyên môn. Xác nhận có thể giới hạn một sheet, đơn vị mm và sai lệch có dấu hay không.
4. Xin quyết định của chủ dự án về tác vụ ưu tiên, đầu ra Excel, cách đo KPI và phạm vi thử. Sau đó mới cân nhắc thử nghiệm kỹ thuật và lựa chọn stack theo [roadmap](docs/04-management/roadmap.md).

## Kiểm tra và quyền còn chờ

Bộ tài liệu tại `9c9cf7f` đã qua kiểm tra link, anchor và whitespace. Khi cập nhật bài học, kiểm tra thêm SVG, cấu trúc Markdown cho XMind và các file mới ngoài Git diff.

Phạm vi hiện tại gồm tài liệu khởi tạo và Bài 01. Cần quyền riêng cho những lần commit và push tiếp theo, triển khai, cài dependency, tạo database, tạo Issue, mở PR hoặc merge.
