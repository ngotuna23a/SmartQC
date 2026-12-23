# Quy ước làm việc với SmartQC

Áp dụng cùng Global AGENTS.md. Bắt đầu từ [README](README.md), đối chiếu [tiến độ](PROGRESS.md), [bàn giao](HANDOFF.md), branch, HEAD và working tree trước khi tiếp tục. Giữ nguyên thay đổi ngoài nhiệm vụ.

## Phạm vi và bằng chứng

- Giai đoạn khởi động tập trung vào Project Initialization & Problem Validation. Khi chưa được duyệt triển khai, chỉ làm nghiên cứu và tài liệu. Chưa chọn stack, khởi tạo project, cài dependency hay tạo database.
- Đi từ tình huống thực tế đến giả thuyết, User Story, Business Rule, Acceptance Criterion và cách kiểm tra. Giữ ID ổn định khi sửa yêu cầu.
- Ghi rõ nguồn, cỡ mẫu và cách đo. Tách lời kể, ước tính, quan sát, tài liệu hãng và kết quả thử nghiệm. Không suy ra bản trùng từ số ID hoặc kết luận thiếu tính năng từ việc chưa tìm thấy tài liệu.
- Dùng Proposed cho đề xuất, In Progress cho việc đang làm, Implemented khi đã có sản phẩm bàn giao cụ thể và Verified khi có kết quả đối chiếu tiêu chí. Ghi rõ đối tượng được kiểm chứng.
- Ưu tiên quy tắc xác định, có ví dụ biên và kết quả mong đợi. Không để AI tự quyết định kết quả QC quan trọng. Giải thích trade-off trước khi đề nghị công nghệ, kiến trúc hay Design Pattern.

## Tài liệu và review

- Viết tiếng Việt, giữ thuật ngữ kỹ thuật và identifier bằng tiếng Anh. README là điểm vào cho mentor. Dùng relative links tới nội dung chi tiết, cập nhật tiến độ và bàn giao khi thay đổi phạm vi hoặc kết quả.
- Chỉ ghi nhận việc học khi có sản phẩm do người học thực hiện và bằng chứng có thể review. Không đưa lịch sử trao đổi hoặc thông tin về công cụ hỗ trợ soạn thảo vào tài liệu public.
- Chỉ dùng ví dụ tổng hợp, ẩn danh. Loại bỏ dữ liệu sản xuất, thông tin nhận dạng, ảnh nội bộ, bản vẽ, metadata nhạy cảm, đường dẫn máy cá nhân và secrets trước khi chia sẻ.
- Kiểm tra link, anchor, diff, file mới, tính nhất quán và dữ liệu nhạy cảm. Với thay đổi sản phẩm đã được duyệt, chạy test liên quan và ghi cả phần chưa kiểm tra được.
- Ưu tiên làm việc và push trực tiếp lên `main` cho tài liệu, bài học và các thay đổi nhỏ, ít rủi ro đã qua kiểm tra khi quy định của repository cho phép. Dùng branch riêng khi thay đổi cần review độc lập, có rủi ro cao hoặc GitHub yêu cầu PR. Không tự đưa các commit chưa được duyệt từ branch khác vào `main`.
- Sau mỗi phần việc SmartQC đã hoàn thành, review diff và chạy các kiểm tra liên quan. Khi đạt, tự stage đúng thay đổi thuộc nhiệm vụ, commit theo Conventional Commits và push lên branch làm việc trên `origin`. Đối chiếu HEAD với GitHub và báo kết quả. Không đưa thay đổi ngoài phạm vi hoặc dữ liệu nhạy cảm lên remote. Nếu kiểm tra chưa đạt, xử lý trước khi push.
- Tạo Issue, mở PR hoặc merge cần quyền riêng. Không sửa repository tham khảo.
