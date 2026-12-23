# Learning Roadmap

**Proposed** · [Tổng quan](../../README.md) · [Roadmap dự án](../04-management/roadmap.md)

Học theo một câu hỏi thực tế trong từng giai đoạn. Mỗi bài cần có sản phẩm người học tự thực hiện, cách kiểm tra và điều còn chưa chắc chắn. Chưa có bài thực hành SmartQC được ghi nhận hoàn thành.

| Thứ tự | Câu hỏi học tập | Bằng chứng để mentor review |
| --- | --- | --- |
| 1. [Top-down và XMind](top-down.md) | Tách chuẩn bị mẫu, thiết lập lệnh, phát hành và nhập kết quả thế nào? | Mind Map có mục tiêu, đầu vào, đầu ra, bước lặp và câu hỏi cần hỏi lại cho mỗi nhánh. |
| 2. [Requirements Engineering](requirements-engineering.md) | Một lời kể dẫn tới User Story nào và có thể bị bác bỏ thế nào? | Review H1 và US-02 theo INVEST, viết một phản ví dụ Given/When/Then cho BR-03. |
| 3. [Clean Code và SOLID](clean-code-solid.md) | Làm sao kiểm tra Min/Max độc lập với bố cục Excel? | So sánh hai cách tổ chức trách nhiệm, tính một ví dụ mới và giải thích khi nào chặn xuất. |
| 4. [Kiến trúc và dữ liệu](architecture-and-data.md) | Làm sao mở lại kết quả theo đúng phiên bản đã dùng? | Phân biệt phạm vi P0 và mô hình lưu lịch sử giả định. Đề xuất khóa cho phép đo lặp và kiểm tra liên kết sai Revision. |
| 5. [Testing Strategy và Git Workflow](testing-and-git.md) | Làm sao phát hiện lỗi cho phép xuất nhầm khi bảng có cả cảnh báo và lỗi? | Thiết kế hai test case và ghi chú review cho diff thay đổi BR-04. |

## Bài thực hành

Mở [Bài 01 · Top-down Approach với XMind](top-down.md) và [nguồn Mind Map](maps/top-down.md). Bài mẫu đổi một giới hạn của CT-17. Bài tự làm thay đổi vị trí dòng để kiểm tra cách nhận diện chỉ tiêu và cấu hình liên quan.

Tiếp tục với [Bài 02 · Requirements Engineering](requirements-engineering.md). Đối chiếu ví dụ US-01 với một trường hợp mã lặp hợp lệ, sau đó tự đánh giá US-02.

Trong [Bài 03 · Clean Code và SOLID](clean-code-solid.md), thử thay đổi vị trí một cột và tìm nguy cơ ghi đè dữ liệu. Dùng các bộ số nhỏ để kiểm tra BR-03 trước khi viết code.

Trong [Bài 04 · Kiến trúc và dữ liệu](architecture-and-data.md), đối chiếu cùng một số đo với hai Revision. Dùng [C4 Context](maps/p0-context.svg) để xác định phạm vi và [ERD](maps/revision-erd.svg) để kiểm tra giả định về lịch sử.

Trong [Bài 05 · Testing Strategy và Git Workflow](testing-and-git.md), so sánh AC-10 với AC-11, rồi tự thiết kế kiểm thử cho biến thể của AC-13. Các kịch bản đang ở mức thiết kế.

## Design Patterns

Trong lộ trình 10 pattern, ưu tiên khảo sát **Strategy** khi có nhiều cách diễn giải dung sai và **Observer** khi nhiều thành phần độc lập cần phản ứng với thay đổi. Trước mỗi bài, giải thích liệu một hàm hoặc lời gọi trực tiếp đã đủ chưa. Chọn các pattern tiếp theo theo vấn đề học tập cùng mentor.

Với từng pattern, chuẩn bị ba đầu ra độc lập khi đến giai đoạn thực hành.

1. Tình huống đời thực, hình minh họa, code và Unit Test.
2. Ví dụ trong framework, ưu tiên .NET, chỉ rõ nơi pattern được sử dụng.
3. Bài tập nâng cao có implementation, Unit Test, tình huống lỗi và nhận xét trade-off.

Ghi tiến độ từng đầu ra kèm liên kết và kết quả kiểm tra. Việc học pattern không tạo yêu cầu đưa pattern đó vào SmartQC.
