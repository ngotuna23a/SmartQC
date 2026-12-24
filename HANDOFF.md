# Bàn giao SmartQC

**24/12/2026 · Project Initialization & Problem Validation**

Bắt đầu từ [README](README.md) và [tiến độ](PROGRESS.md). Mục tiêu hiện tại là xác định thao tác đáng cải tiến trước khi chọn công nghệ.

## Trạng thái khi chuẩn bị review

- Tài liệu khởi tạo và Bài 01–04 đã vào `main` qua [PR #1](https://github.com/ngotuna23a/SmartQC/pull/1). Tiếp tục các bài học trên `main` theo [quy ước Git](AGENTS.md). Kiểm tra branch, HEAD, diff, file untracked và trạng thái đồng bộ với remote trước khi làm việc.
- Tài liệu hiện gồm hướng dẫn làm việc, tổng quan, nghiên cứu, phạm vi đề xuất, lộ trình học và quản lý tiến độ. Chưa có ứng dụng, database hoặc test suite.
- Từ ServicePass, kế thừa cách chia nhỏ vấn đề, ghi nguồn, nối User Story với Business Rule và Acceptance Criterion, tách bằng chứng kiểm thử khỏi kế hoạch. Không áp dụng nghiệp vụ, dữ liệu khảo sát, thiết kế hoặc thời hạn của dự án đó.

## Thứ tự tiếp tục

Đã soạn [Bài 05](docs/01-learning/testing-and-git.md). Người học tự thiết kế Unit Test và E2E cho biến thể AC-13, rồi đối chiếu với diff tại `1ad4fec`. Chưa ghi nhận kết quả thực hành hoặc chạy test sản phẩm. Mốc tiếp theo của dự án là xác nhận tác vụ theo [roadmap](docs/04-management/roadmap.md).

1. Đã [đếm trên ảnh và đối chiếu dữ liệu A/B](docs/02-product/form-walkthrough.md). Dùng hai [phiếu T0–T4](docs/02-product/user-research.md#observation-sheet) riêng khi quan sát. Phân biệt 121 giá trị hiển thị trên mẫu TEST với số thao tác nhập tay còn chưa biết. E2 chưa rõ đơn vị “dòng”, chưa có baseline cho P0.
2. Dùng [phiếu đối chiếu lượt B](docs/02-product/form-walkthrough.md#đối-chiếu-cấu-hình-trước-và-sau-lượt-b) trước khi đặt lại lệnh. Xác minh đường import, trường đích của Max và trường hợp Min bằng Max theo [tài liệu hãng](docs/02-product/competitor-analysis.md#những-gì-cần-giữ-khi-sửa-dung-sai).
3. Review [BR-01 đến BR-04](docs/02-product/mvp-scope.md) với người có chuyên môn. Khi đã biết vị trí đo, mã lặp chỉ gây cảnh báo, kể cả khi cùng vị trí nhưng khác thông số. Giữ nguyên giá trị từng dòng khi xuất. Bốn ảnh chưa xác nhận vị trí từ số khoanh tròn hay cột kết quả. Cần xác minh cách nhận biết vị trí, cách xử lý khi chưa rõ vị trí và cách biểu diễn sai lệch dưới.
4. Xin quyết định của chủ dự án về tác vụ ưu tiên, đầu ra Excel, cách đo KPI và phạm vi thử. Sau đó mới cân nhắc thử nghiệm kỹ thuật và lựa chọn stack theo [roadmap](docs/04-management/roadmap.md).

## Kiểm tra và quyền còn chờ

Kiểm tra link, anchor, whitespace và file untracked. Khi sửa [MVP Scope](docs/02-product/mvp-scope.md), đối chiếu lại ma trận TC-01 đến TC-13 trong Bài 05. Cần xác nhận cách biểu diễn vị trí đo để chạy trọn luồng AC-10 đến AC-13.

Phạm vi hiện tại là nghiên cứu và tài liệu học tập. Sau mỗi phần việc đạt kiểm tra, tự commit và push theo [quy ước Git](AGENTS.md). Triển khai, cài dependency, tạo database, tạo Issue, mở PR hoặc merge vẫn cần quyền riêng.
