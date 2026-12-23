# Roadmap theo bằng chứng

[Tổng quan](../../README.md) · [Tiến độ](../../PROGRESS.md) · [Bàn giao](../../HANDOFF.md)

Các mốc sau phụ thuộc vào kết quả kiểm chứng và quyết định của chủ dự án. Chưa ấn định thời hạn triển khai.

## Project Initialization & Problem Validation · In Progress

| Mốc | Việc cần làm | Căn cứ để đi tiếp |
| --- | --- | --- |
| Chuẩn bị review | Tập hợp lời kể, đối chiếu tài liệu hãng và soạn phạm vi thử. | Mentor truy được từ vấn đề đến giả thuyết, tiêu chí và câu hỏi mở. |
| Xác nhận tác vụ | Quan sát một lượt tạo và một lượt sửa bằng mẫu tổng hợp theo [kế hoạch đo](../02-product/user-research.md). | Xác định mốc thời gian, công đoạn lặp và bước gây làm lại. |
| So sánh cách xử lý | Đối chiếu thao tác hiện tại với quy trình Revision, thử cải tiến ngay trong Excel nếu phù hợp. | Chỉ ra phần chi phí còn lại và trường hợp không cần xây thêm công cụ. |
| Chốt phạm vi | Review [P0 và các trường hợp biên](../02-product/mvp-scope.md). | Chủ dự án xác nhận tác vụ, đầu vào, đầu ra, quy ước nghiệp vụ và mục tiêu đo. Ghi riêng phản hồi mentor. |

## Phase 1 · Smart Inspection Form Designer · Proposed

1. **Kiểm tra tính khả thi** — Khi được duyệt, chuẩn bị bảng tổng hợp và đáp án. So sánh lựa chọn đọc/ghi Excel theo độ chính xác, bảo toàn dữ liệu, mức hỗ trợ định dạng, license và chi phí bảo trì. Nếu đầu ra không dùng được, xem lại P0.
2. **Thiết kế vừa đủ** — Mô tả Use Case và yêu cầu chất lượng. Chọn cách triển khai sau khi so sánh nhu cầu chạy local, chia sẻ và lưu trữ. Ghi ADR cho quyết định quan trọng. Chỉ bổ sung C4, ERD, UI và API contract khi có ranh giới tương ứng.
3. **Thử một luồng trọn vẹn** — Sau khi được phép triển khai, kiểm tra quy tắc bằng Unit Test, đọc/ghi bằng Integration Test, chạy E2E từ import đến mở lại bản xuất. Bao gồm dữ liệu sai, giá trị biên, lỗi ghi và regression.
4. **Đánh giá** — Chạy lại cùng tác vụ với 50 dòng, so sánh thời gian, lỗi và công việc chuyển tiếp. Chỉ mở rộng sang Master Template, Change Detection hoặc quản lý phiên bản khi có bằng chứng về phần việc còn lặp.

## Hướng dài hạn · Proposed

| Giai đoạn | Câu hỏi cần giải quyết trước | Hướng nghiên cứu |
| --- | --- | --- |
| Phase 2 · Paperless Inspection | Ai được phát hành, nhập, phê duyệt và xử lý xung đột khi mất mạng? | Admin, Inspector, Approver, tablet, OK/NG, ảnh, ghi chú, chữ ký, Offline Sync, Dashboard và triển khai nội bộ. |
| Phase 3 · AI Engineering | Quy tắc xác định còn bỏ sót gì và có tập đánh giá được phép sử dụng không? | Nhận diện cấu trúc, ghép trường theo ngữ nghĩa, trích xuất tiêu chuẩn, gợi ý cấu hình và đánh giá khả năng đọc bản vẽ. |

Mọi đề xuất AI ảnh hưởng đến chất lượng cần con người xem xét. AI không tự quyết định kết quả kiểm tra quan trọng.
