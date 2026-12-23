# Bài 05 · Testing Strategy và Git Workflow

[Learning Roadmap](README.md) · [Bài 04](architecture-and-data.md) · [User Stories, Business Rules và Acceptance Criteria](../02-product/mvp-scope.md)

**Hai dòng cùng mã CT-17 đã được cảnh báo. Nếu dòng 20 thiếu mã, người dùng còn được xuất file không?** Theo BR-04, lỗi thiếu mã vẫn chặn xuất. Một test chỉ kiểm tra xem cảnh báo có xuất hiện sẽ bỏ sót quyết định quan trọng này.

Bài học hướng dẫn thiết kế test và đọc một thay đổi thật trong Git. Các kịch bản sản phẩm dưới đây ở trạng thái **chưa chạy**. SmartQC chưa có ứng dụng hay test suite.

## 1. Chọn mức kiểm thử theo rủi ro

| Mức | Câu hỏi cần trả lời | Ví dụ |
| --- | --- | --- |
| Unit Test | Một quy tắc có cho đúng kết quả khi biết đầu vào? | Truyền ba số vào phép tính của [Bài 03](clean-code-solid.md). Kiểm tra riêng trường hợp hai sai lệch bằng nhau. |
| Integration Test | Các phần phối hợp có giữ đúng dữ liệu khi qua ranh giới file? | Đọc ô Excel dạng text chứa `01`, xuất rồi mở lại và kiểm tra số 0 đầu. |
| End-to-End Test (E2E) | Người thiết kế có hoàn thành được tác vụ từ đầu đến cuối? | Import, xem Preview, thử xuất khi có lỗi, sửa ở nguồn, nhập lại rồi mở file mới. |

Dùng Unit Test để thử nhiều tổ hợp số. Dùng file tổng hợp khi cần kiểm tra định dạng hoặc thao tác ghi. Dành E2E cho những quyết định người dùng thực sự nhìn thấy, như cho phép hay chặn xuất. Một AC có thể cần nhiều mức kiểm thử.

## 2. Từ yêu cầu đến test case

Mỗi dòng dưới đây là một kịch bản đề xuất. Tra ID trong [MVP Scope](../02-product/mvp-scope.md) để xem điều kiện đầy đủ. Mức ghi trong bảng là nơi bắt đầu kiểm tra.

| Test | AC | Quy tắc | Mức | Điều phải quan sát |
| --- | --- | --- | --- | --- |
| TC-01 | AC-01 | BR-01 | Integration | Thiếu cột sai lệch dưới thì nêu đúng cột, dừng xử lý và không tạo file xuất. |
| TC-02 | AC-02 | BR-01 | Integration | Báo cả tên trống ở dòng 8 và chữ trong ô số ở dòng 9. Không thay dữ liệu thiếu bằng 0. |
| TC-03 | AC-03 | BR-02 | Unit | Với `01`, ` 01 `, `1`, chỉ hai mã đầu thuộc cùng nhóm sau khi bỏ khoảng trắng hai đầu. |
| TC-04 | AC-04 | BR-03 | Unit | 10,00 với −0,10 và +0,20 cho Min 9,90 và Max 10,20 mm. |
| TC-05 | AC-05 | BR-03 | Unit | Hai sai lệch bằng 0 hợp lệ, cả hai giới hạn bằng 10,00 mm. |
| TC-06 | AC-06 | BR-03 | Unit | Dưới +0,20 và trên +0,10 phải báo lỗi thứ tự, không tự đổi chỗ. |
| TC-07 | AC-07 | BR-01, BR-04 | E2E | Bảng 50 dòng thiếu một mã. Preview chỉ đúng dòng, cột bằng tiếng Việt và chặn xuất. |
| TC-08 | AC-08 | BR-03, BR-04 | E2E | Sau khi sửa và nhập lại, mở file mới để đối chiếu đủ 50 dòng, thứ tự, 100 giới hạn và tính nguyên vẹn của file nguồn. |
| TC-09 | AC-09 | BR-04 | Integration | Giả lập lỗi ghi ở đích thử nghiệm. Báo thất bại, không báo thành công và giữ nguyên file nguồn. |
| TC-10 | AC-10 | BR-02, BR-04 | E2E | CT-17 ở hai vị trí khác nhau. Cảnh báo cả hai dòng, cho xuất và giữ đủ hai dòng. |
| TC-11 | AC-11 | BR-01, BR-02, BR-04 | E2E | Thêm lỗi thiếu mã ở dòng 20 vào TC-10. Vẫn hiện cả hai cảnh báo và chặn xuất. |
| TC-12 | AC-12 | BR-02, BR-04 | E2E | Cùng mã, vị trí và thông số. Cảnh báo, xuất ngay, giữ cả hai dòng. |
| TC-13 | AC-13 | BR-02, BR-03, BR-04 | E2E | Cùng mã và vị trí, cùng Min 9,90 mm. Cảnh báo đúng Max 10,15 và 10,20 mm theo từng dòng, xuất không cần xác nhận và giữ cả hai giá trị. |

**Điểm còn thiếu để chạy E2E** — TC-10 đến TC-13 giả định đã biết vị trí đo. Mẫu năm cột chưa quy định cách nhận diện vị trí đó. Có thể thảo luận quy tắc bằng ví dụ đã gắn vị trí, nhưng cần xác nhận cách biểu diễn trên Excel trước khi chạy toàn luồng. Không suy ra vị trí từ số dòng.

## 3. Bài mẫu về regression

Giả sử sau một thay đổi, Preview vẫn báo lỗi dòng 20 nhưng người dùng có thể xuất file. Đây là lỗi giả định để luyện cách tái hiện. **Regression test** là test được giữ lại để phát hiện lỗi quay trở lại ở những lần sửa sau.

Chuẩn bị một bảng tổng hợp 50 dòng hợp lệ. Dòng 8 và 12 cùng mã CT-17, lần lượt ở bên trái và bên phải. 48 dòng còn lại có mã riêng và không dùng CT-17. Dòng 20 ban đầu có mã CT-20. Dùng bản sao độc lập cho mỗi lượt và thư mục đích trống để tránh nhầm file cũ với file vừa xuất.

| Lượt | Thay đổi duy nhất | Preview mong đợi | Kết quả khi thử xuất |
| --- | --- | --- | --- |
| A · TC-10 | Giữ bảng ban đầu | Cảnh báo tại dòng 8 và 12 | Có file mới, giữ cả hai dòng. |
| B · TC-11 | Xóa mã CT-20 trên bản sao | Hai cảnh báo cũ và lỗi thiếu mã tại dòng 20 | Không có file mới. |
| C · Nhập lại | Điền lại CT-20 vào bản B rồi import lại | Hết lỗi dòng 20, còn hai cảnh báo | Xuất được file mới, đủ 50 dòng. |

Nếu lượt B xuất được file, hãy ghi riêng danh sách lỗi và quyết định cho phép xuất. Nếu B bị chặn đúng nhưng C vẫn bị chặn, kiểm tra xem lỗi của lần nhập trước có còn được giữ lại không. Đây là hai hướng điều tra, chưa phải kết luận về nguyên nhân.

Khi có ứng dụng, tái hiện lỗi trên phiên bản trước sửa, viết test bắt được lỗi rồi chạy lại cả A, B và C sau sửa. Đối chiếu nội dung file ở lượt A và C. Việc chỉ thấy thông báo “thành công” chưa đủ chứng minh dữ liệu được giữ nguyên.

### Cách ghi bằng chứng

Ghi lại commit, môi trường, bộ dữ liệu tổng hợp, bước thao tác, kết quả mong đợi, kết quả thực tế và lý do nếu không chạy được. Mỗi lần chạy cần có trạng thái riêng.

| Trạng thái | Khi sử dụng |
| --- | --- |
| Not run | Chưa thực hiện test. |
| Blocked | Đã xác định điều kiện còn thiếu khiến test không thể tiếp tục. |
| Failed | Kết quả quan sát khác kỳ vọng. |
| Passed | Đã thực hiện và đối chiếu đủ các điều kiện của test. |

Để đánh giá thời gian, dùng [phiếu quan sát T0–T4](../02-product/user-research.md#observation-sheet). Thời gian chạy test tự động không đại diện cho số phút người thiết kế cần để hoàn thành bảng.

## 4. Đọc một diff thật trong Git

Từ thư mục gốc SmartQC, chạy ba lệnh chỉ đọc sau trong PowerShell.

```powershell
git show -s --format="%h %s" 1ad4fec
git diff --stat "1ad4fec^" 1ad4fec -- docs/02-product/mvp-scope.md
git diff "1ad4fec^" 1ad4fec -- docs/02-product/mvp-scope.md
```

`1ad4fec^` chỉ commit cha của `1ad4fec`. Riêng file phạm vi MVP có 9 dòng thêm và 5 dòng xóa. Tìm phần BR-04 và bốn dòng AC-10 đến AC-13 được bổ sung. Khi review, thử bỏ qua AC-11 và giải thích lỗi nào có thể lọt qua nếu chỉ kiểm tra các bảng được phép xuất.

### Quy trình cho một thay đổi nhỏ

1. **Trước khi sửa** — Dùng `git status -sb -uall` và `git log -1 --oneline` để xác định branch, HEAD và thay đổi có sẵn.
2. **Trước khi stage** — Đọc `git diff`, kiểm tra riêng file untracked và chạy các kiểm tra liên quan. Với tài liệu, kiểm tra link, ví dụ và dữ liệu nhạy cảm. Với sản phẩm, ghi cả test chưa chạy.
3. **Trước khi commit** — Stage đúng file thuộc nhiệm vụ bằng `git add -- <path>`. Review `git diff --cached` và chạy `git diff --cached --check`. Lệnh kiểm tra whitespace không xác minh tính đúng của Business Rules.
4. **Sau khi kiểm tra đạt** — Commit theo Conventional Commits. Với tài liệu nhỏ, push trực tiếp lên `main` khi được phép theo [quy ước SmartQC](../../AGENTS.md). Nếu remote đã tiến lên, đối chiếu thay đổi trước khi tiếp tục, tránh force push.
5. **Sau khi push** — So sánh kết quả `git rev-parse HEAD` với SHA trả về từ `git ls-remote --heads origin refs/heads/main` khi làm trên main. Kiểm tra lại working tree.

## 5. Bài tự làm

Dùng TC-13 làm điểm xuất phát. Giữ nguyên mã và vị trí, chỉ đổi sai lệch dưới của dòng 12 thành +0,25 mm trong khi sai lệch trên là +0,20 mm. Danh nghĩa vẫn là 10,00 mm.

1. Viết Given/When/Then cho quyết định xuất file. Phân biệt điều đã quy định trong BR-02 đến BR-04 với thông tin chưa đủ để kết luận về cách hiển thị.
2. Chọn một Unit Test và một E2E để bảo vệ hành vi này. Nêu rõ dữ liệu cần giữ nguyên sau khi sửa lỗi rồi nhập lại.
3. Tìm đoạn diff của `1ad4fec` liên quan đến quyết định xuất. Viết ghi chú review gồm quy tắc, rủi ro và kết quả mong đợi. Ghi rõ trạng thái nếu chưa chạy test.

**Bằng chứng để mentor review** gồm hai test case, trích đoạn diff ngắn và cách phân biệt lỗi chặn xuất với cảnh báo. Người học có thể hoàn thành phần thiết kế test bằng tài liệu hiện có.
