# Bàn giao SmartQC

**23/12/2026 · Project Initialization & Problem Validation**

Bắt đầu từ [README](README.md) và [tiến độ](PROGRESS.md). Mục tiêu hiện tại là xác định thao tác đáng cải tiến trước khi chọn công nghệ.

## Trạng thái khi chuẩn bị review

- Đã tạo branch local `docs/project-initialization` từ `main` tại `7f2c36d`. Kiểm tra lại branch, HEAD, diff và file untracked trước khi tiếp tục. Không giả định tài liệu đã được commit hoặc công khai.
- Tài liệu hiện gồm hướng dẫn làm việc, tổng quan, nghiên cứu, phạm vi đề xuất, lộ trình học và quản lý tiến độ. Chưa có ứng dụng, database hoặc test suite.
- Từ ServicePass, kế thừa cách chia nhỏ vấn đề, ghi nguồn, nối User Story với Business Rule và Acceptance Criterion, tách bằng chứng kiểm thử khỏi kế hoạch. Không áp dụng nghiệp vụ, dữ liệu khảo sát, thiết kế hoặc thời hạn của dự án đó.

## Thứ tự tiếp tục

1. Đọc [E1–E6 và kịch bản quan sát](docs/02-product/user-research.md). Hỏi rõ “nhập liệu và kiểm tra” dùng để mô tả thiết kế mẫu hay nhập kết quả.
2. Đối chiếu [quy trình Revision](docs/02-product/competitor-analysis.md) với cách người dùng sửa một dòng. Ghi thao tác, quan hệ lịch sử và cấu hình bị mất nếu có.
3. Review [BR-01 đến BR-04](docs/02-product/mvp-scope.md) với người có chuyên môn. Xác nhận có thể giới hạn một sheet, đơn vị mm và sai lệch có dấu hay không.
4. Xin quyết định của chủ dự án về tác vụ ưu tiên, đầu ra Excel, cách đo KPI và phạm vi thử. Sau đó mới cân nhắc thử nghiệm kỹ thuật và lựa chọn stack theo [roadmap](docs/04-management/roadmap.md).

## Kiểm tra và quyền còn chờ

Đợt kiểm tra local ngày 23/12/2026 bao gồm 10 file Markdown. Đã đối chiếu đủ 16 mục README, 47 relative links giữa các file và 16 anchor mục lục. Không phát hiện liên kết nội bộ hỏng hoặc dữ liệu nhạy cảm khi rà soát. `git diff --check` đạt. Đã kiểm tra riêng whitespace của 9 file untracked bằng `git diff --no-index --check`. Git cảnh báo chuyển LF sang CRLF khi xử lý các file mới trên Windows.

Phạm vi được duyệt hiện dừng ở tài liệu local. Cần quyền riêng trước khi triển khai, cài dependency, tạo database, commit, push, tạo Issue, mở PR hoặc merge.
