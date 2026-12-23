# Bàn giao SmartQC

**23/12/2026 · Project Initialization & Problem Validation**

Bắt đầu từ [README](README.md) và [tiến độ](PROGRESS.md). Mục tiêu hiện tại là xác định thao tác đáng cải tiến trước khi chọn công nghệ.

## Trạng thái khi chuẩn bị review

- Bộ tài liệu khởi tạo và Bài 01 đã được push trên `docs/project-initialization` tại `cedb8ca`. Tiếp tục trên branch này và đối chiếu HEAD, diff, file untracked trước khi làm việc.
- Tài liệu hiện gồm hướng dẫn làm việc, tổng quan, nghiên cứu, phạm vi đề xuất, lộ trình học và quản lý tiến độ. Chưa có ứng dụng, database hoặc test suite.
- Từ ServicePass, kế thừa cách chia nhỏ vấn đề, ghi nguồn, nối User Story với Business Rule và Acceptance Criterion, tách bằng chứng kiểm thử khỏi kế hoạch. Không áp dụng nghiệp vụ, dữ liệu khảo sát, thiết kế hoặc thời hạn của dự án đó.

## Thứ tự tiếp tục

Sau [Bài 01](docs/01-learning/top-down.md), chuyển sang [Bài 02](docs/01-learning/requirements-engineering.md). Bài mẫu phân tích US-01. Người học tự review US-02 theo INVEST và viết phản ví dụ cho BR-03. Chưa có bài làm hoặc kết quả quan sát thực tế.

1. E2 gồm cả chuẩn bị biểu mẫu và nhập kết quả. Dùng [phiếu T0–T4](docs/02-product/user-research.md#observation-sheet) cho hai lượt riêng. Chưa có baseline cho P0.
2. Đối chiếu [quy trình Revision](docs/02-product/competitor-analysis.md) với cách người dùng sửa một dòng. Ghi thao tác, quan hệ lịch sử và cấu hình bị mất nếu có.
3. Review [BR-01 đến BR-04](docs/02-product/mvp-scope.md) với người có chuyên môn. Khi đã biết vị trí đo, mã lặp chỉ gây cảnh báo, kể cả khi cùng vị trí nhưng khác thông số. Giữ nguyên giá trị từng dòng khi xuất. Cần xác minh cách nhận biết vị trí, cách xử lý khi chưa rõ vị trí và cách biểu diễn sai lệch dưới.
4. Xin quyết định của chủ dự án về tác vụ ưu tiên, đầu ra Excel, cách đo KPI và phạm vi thử. Sau đó mới cân nhắc thử nghiệm kỹ thuật và lựa chọn stack theo [roadmap](docs/04-management/roadmap.md).

## Kiểm tra và quyền còn chờ

Bộ tài liệu tại `9c9cf7f` đã qua kiểm tra link, anchor và whitespace. Khi cập nhật bài học, kiểm tra thêm SVG, cấu trúc Markdown cho XMind và các file mới ngoài Git diff.

Phạm vi hiện tại là nghiên cứu và tài liệu học tập. Cần quyền riêng cho những lần commit và push tiếp theo, triển khai, cài dependency, tạo database, tạo Issue, mở PR hoặc merge.
