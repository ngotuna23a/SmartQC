# Bài 01 · Top-down Approach với XMind

[Learning Roadmap](README.md) · [Nguồn Markdown cho XMind](maps/top-down.md) · [Kịch bản quan sát](../02-product/user-research.md)

**Câu hỏi của bài học** — Khi một chỉ tiêu thay đổi, người thiết kế thực sự phải làm lại bao nhiêu việc trên 49 dòng còn lại?

Top-down là cách bắt đầu từ kết quả cần đạt, chia thành các phần việc nhỏ hơn rồi xác định cách kiểm tra từng phần. Dừng chia khi có thể nói rõ ai làm gì, dựa vào đầu vào nào và nhìn vào đâu để biết việc đã xong.

## 1. Xác định kết quả trước khi chia việc

Giả sử có một bảng tổng hợp gồm 50 dòng, mã từ `CT-01` đến `CT-50`. Chỉ tiêu `CT-17` cần đổi sai lệch trên từ +0,20 xuống +0,15 mm. Các giá trị khác giữ nguyên. Đây là ví dụ học tập theo [BR-03 đề xuất](../02-product/mvp-scope.md), chưa phải dữ liệu quan sát.

| CT-17 · mm | Danh nghĩa | Sai lệch dưới | Sai lệch trên | Min | Max |
| --- | ---: | ---: | ---: | ---: | ---: |
| Trước khi sửa | 10,00 | −0,10 | +0,20 | 9,90 | 10,20 |
| Sau khi sửa | 10,00 | −0,10 | +0,15 | 9,90 | 10,15 |

Kết quả cần đối chiếu là **một giá trị nguồn đổi và một giới hạn tính lại**. Min vẫn bằng 9,90 mm. Bảng giữ đủ 50 mã, đúng thứ tự và 49 dòng còn lại khớp bản ban đầu. Cần kiểm tra cả bảng dù chỉ sửa một dòng.

## 2. Chia mục tiêu thành bốn nhánh

![Sơ đồ cây gồm chuẩn bị bảng, cấu hình lệnh, xác định bản phát hành và nhập kết quả](maps/top-down.svg)

Sơ đồ phân chia trách nhiệm. Chỉ nhánh đầu nằm trọn trong bài thử P0. Ba nhánh sau giúp kiểm tra liệu công sức có bị chuyển sang bước khác.

| Nhánh | Đầu vào | Đầu ra cần quan sát | Khi nào phải làm lại? |
| --- | --- | --- | --- |
| Chuẩn bị bảng | Bảng gốc và yêu cầu đổi CT-17 | Bảng đối chiếu đủ 50 dòng | Sai dấu, sai mã hoặc có thay đổi ngoài yêu cầu. |
| Cấu hình lệnh | Bảng đã kiểm tra và cấu hình hiện có | Danh sách trường giữ được và trường phải đặt lại | Lệnh tham chiếu sai trường hoặc mất cấu hình. |
| Xác định bản phát hành | Định nghĩa hiện có và bản sửa | Người thiết kế chỉ ra được bản dự kiến dùng và quan hệ với bản cũ | Chọn nhầm định nghĩa hoặc không xác định được bản cần dùng. |
| Nhập kết quả | Mẫu được chọn trong tình huống giả lập | Người nhập chỉ ra giới hạn hiển thị cho CT-17 | Vẫn thấy Max cũ, cần truy lại bản đã chọn và lệnh liên quan. |

**Ví dụ về điểm dừng** — “Kiểm tra Excel” còn quá rộng. Với CT-17, tách thành tìm đúng mã, đối chiếu hai sai lệch và tính lại giới hạn. Dừng ở phép so sánh Max với 10,15 mm vì đã có kết quả có thể kiểm tra độc lập.

## 3. Thực hành trong XMind

1. Mở XMind Desktop, chọn **File → Import → Markdown (.md)** rồi chọn [top-down.md](maps/top-down.md). Xem [hướng dẫn nhập Markdown của XMind](https://xmind.com/user-guide/markdown-to-mind-map).
2. Giữ một bản gốc để đối chiếu. Trên bản làm việc, đánh dấu thao tác luôn cần làm và thao tác chỉ phát sinh khi có lỗi. Mỗi nhánh cần một câu hỏi mà người trực tiếp thao tác có thể trả lời bằng ví dụ.
3. Dùng [E1–E6](../02-product/user-research.md) để đánh dấu lời kể liên quan. Gắn nhãn **Giả định** cho phần chưa quan sát. Ví dụ, E5 ghi nhận khó khăn với nhiều ID. Việc mất toàn bộ cấu hình vẫn cần kiểm chứng.
4. Tự phân tích biến thể **CT-17 đổi vị trí trong bảng, các giá trị giữ nguyên**. Viết cách nhận ra cùng một chỉ tiêu và giải thích tiêu chí nào của bài gốc phải điều chỉnh.

## 4. Từ sơ đồ đến buổi quan sát

Đề nghị người tham gia diễn lại một lần sửa trên dữ liệu tổng hợp. Chỉ quan sát trong môi trường được phép. Không phát hành thật. Nếu chưa có Designer, ghi rõ phần chưa thể kiểm tra.

| Mốc | Sự kiện cần ghi lại | Cách dùng |
| --- | --- | --- |
| T0 | Nhận bảng và yêu cầu sửa | Bắt đầu đo chuẩn bị. |
| T1 | Đối chiếu xong 50 dòng, bảng sẵn sàng bàn giao | T1 − T0 là thời gian chuẩn bị. |
| T2 | Cấu hình xong và xác định đúng bản sẵn sàng phát hành | T2 − T1 là thời gian chuyển tiếp. T2 − T0 là tổng đến cùng đầu ra. |
| T3 | Bắt đầu nhập kết quả giả lập, nếu có | Ghi riêng để làm rõ mốc gần 60 phút trong E2. |

Với từng lượt, ghi thời gian thao tác và chờ, số dòng kiểm tra, số dòng phải đặt lại lệnh, nguyên nhân quay lại và lỗi còn sót. Nếu bỏ qua một mốc, ghi “chưa quan sát” thay vì điền 0 phút.

**Hai tình huống cần phân biệt** — Nếu ID đổi nhưng lịch sử vẫn liên tục và lệnh còn nguyên, hãy kiểm tra cách người dùng tìm bản hiện hành. Nếu đúng bản nhưng lệnh mất sau khi đổi bố cục, hãy tìm thao tác làm mất liên kết. Đối chiếu [tài liệu Revision](../02-product/competitor-analysis.md) trước khi kết luận có mẫu trùng.

## 5. Bằng chứng để mentor review

- Mind Map do người học chỉnh sửa, có bốn nhánh và phân biệt bước bắt buộc với bước làm lại.
- Một ví dụ cho tình huống đổi vị trí CT-17, kèm kết quả mong đợi và một trường hợp cách nhận diện có thể sai.
- Một kết luận có điều kiện về [H1, H2 hoặc H3](../02-product/problem-statement.md), nêu bằng chứng nào sẽ khiến người học đổi ý.

Bài mẫu và sơ đồ khởi đầu là tài liệu hướng dẫn. Chỉ ghi nhận hoàn thành khi có bài làm của người học.
