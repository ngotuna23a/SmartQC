# Bài 03 · Clean Code và SOLID

[Learning Roadmap](README.md) · [Bài 02](requirements-engineering.md) · [US-02, BR-03 và AC-04–06](../02-product/mvp-scope.md)

**Nếu cột sai lệch dưới chuyển từ D sang F, vì sao phải kiểm tra lại phép tính Min?** Hãy tìm chỗ phụ thuộc vào địa chỉ ô trong hai cách viết dưới đây. Mục tiêu là kiểm tra được phép tính khi chỉ có ba con số, rồi kiểm tra riêng việc lấy đúng số từ Excel.

Bài này dùng pseudocode và dữ liệu tổng hợp theo quy tắc dự thảo. Chưa có implementation hay quyết định chọn thư viện Excel.

## 1. Đọc một đoạn xử lý khó kiểm tra

Giả sử dòng 8 có kích thước danh nghĩa 10,00 mm tại C8, sai lệch dưới −0,10 mm tại D8 và sai lệch trên +0,20 mm tại E8. Cột F và G dành cho kết quả trong ví dụ ban đầu.

```text
ProcessRow(sheet, row)
    x = ReadNumber(sheet, row, "C")
    a = ReadNumber(sheet, row, "D")
    b = ReadNumber(sheet, row, "E")
    if a > b
        ShowMessage("Sai thứ tự sai lệch")
        return
    WriteNumber(sheet, row, "F", x + a)
    WriteNumber(sheet, row, "G", x + b)
```

Để kiểm tra riêng phép cộng, người thử phải chuẩn bị sheet, chạy cả thao tác ghi và đọc lại hai ô. Khi đổi bố cục, nếu chỉ sửa địa chỉ đọc từ D sang F thì lệnh ghi Min vào F có thể đè lên sai lệch dưới. Tên `a` và `b` cũng khiến người review phải tra lại ý nghĩa từng cột.

## 2. Tách quy tắc khỏi bố cục

Đặt tên theo nghiệp vụ. `lowerDeviation` là sai lệch dưới **có dấu**, còn `min` là giới hạn đã tính. Với AC-04, hai giá trị lần lượt là −0,10 và 9,90 mm. Nếu lấy 10 trừ đi −0,10 thì kết quả sai thành 10,10 mm.

```text
CalculateLimits(nominal, lowerDeviation, upperDeviation)
    if lowerDeviation > upperDeviation
        return Error("InvalidDeviationOrder")

    min = nominal + lowerDeviation
    max = nominal + upperDeviation
    return Limits(min, max)
```

Đây là ví dụ **hàm thuần**. Cùng ba số đầu vào luôn cho cùng kết quả. Hàm không đọc file, thay đổi dữ liệu nguồn hay hiển thị thông báo. Tên mã lỗi chỉ dùng để minh họa.

| Phần việc | Trách nhiệm | Cách kiểm tra riêng |
| --- | --- | --- |
| Đọc bảng | Ánh xạ cột theo mẫu đã biết. Phân biệt ô trống với số 0. Giữ số dòng để báo lỗi. | Đổi thứ tự cột trên mẫu thử. Kiểm tra ba giá trị đọc được hoặc lỗi cấu trúc nếu mẫu chưa được hỗ trợ. |
| Tính giới hạn | Nhận ba số cùng đơn vị mm theo BR-03. Trả hai giới hạn hoặc lỗi thứ tự. | Đưa trực tiếp các bộ số ở mục 4 vào phép tính. |
| Tổng hợp kết quả | Gắn lỗi với dòng, kiểm tra mã lặp giữa các dòng và phân biệt Warning với Error theo BR-02, BR-04. | Hai dòng hợp lệ có Max khác nhau trong AC-13 vẫn được giữ. Lỗi thiếu mã ở AC-11 vẫn chặn xuất. |
| Xuất file | Khi đủ điều kiện, ghi giá trị nguồn và giới hạn vào file mới. | Mở lại file, so thứ tự và dữ liệu với đáp án. Đối chiếu file gốc theo AC-08 và kiểm tra lỗi ghi theo AC-09. |

Nếu đổi vị trí cột, cần xem lại ánh xạ đầu vào và đầu ra. Nếu đổi lời báo lỗi tiếng Việt, chỉ phần diễn giải lỗi cần thay đổi. Bốn phần việc có thể là các hàm nhỏ. Chưa có lý do để tạo bốn project hay bốn interface.

## 3. Dùng SOLID để đặt câu hỏi khi review

| Nguyên tắc | Câu hỏi | Áp dụng trong ví dụ |
| --- | --- | --- |
| S · Single Responsibility | Những thay đổi nào đến từ các yêu cầu khác nhau? | Người thiết kế đổi mẫu Excel và người phụ trách QC đổi quy tắc tính. Tách hai lý do sửa này khỏi nhau. |
| O · Open/Closed | Khi có mẫu thứ hai, có thể hỗ trợ nó mà giữ nguyên phép tính đã kiểm tra không? | Nếu hai mẫu cùng quy ước dấu, bổ sung cách đọc mẫu mới. Chờ có mẫu cụ thể trước khi thiết kế cơ chế mở rộng. |
| L · Liskov Substitution | Nếu thay một bộ đọc bằng bộ đọc khác có cùng cam kết, kết quả quan sát được có còn đúng không? | Bộ đọc mới tự biến ô trống thành 0 sẽ khiến dữ liệu thiếu đi qua như AC-05. Nó vi phạm cam kết phân biệt thiếu dữ liệu và số 0. |
| I · Interface Segregation | Phần chỉ đọc có buộc phải phụ thuộc vào thao tác ghi không? | Nếu sau này cần interface, chỉ cung cấp thao tác mà bên sử dụng cần. Phép tính đã nhận đủ ba số nên không cần interface Excel. |
| D · Dependency Inversion | Ai định nghĩa dữ liệu mà quy tắc QC cần? | Nghiệp vụ xác định ba đại lượng đầu vào. Phần tích hợp Excel chuyển dữ liệu về dạng đó. Kiểu ô và workbook ở ngoài phép tính. |

**Điểm dừng** — Với một quy ước sai lệch có dấu, một hàm là đủ. Chỉ cân nhắc Strategy khi thực sự tồn tại nhiều quy tắc tính cần thay thế nhau. Hai bố cục Excel khác nhau vẫn có thể dùng chung một quy tắc.

Đọc thêm [SOLID Relevance của Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html) và [Architectural principles của Microsoft](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles).

## 4. Kiểm tra bằng bộ số nhỏ

Che cột kết quả, tự tính rồi đối chiếu. Tất cả giá trị dùng mm. Hai dòng cuối là ví dụ bổ sung để học, chưa thay đổi Acceptance Criteria của MVP.

| Trường hợp | Danh nghĩa | Dưới | Trên | Kết quả mong đợi |
| --- | ---: | ---: | ---: | --- |
| AC-04 · Khác dấu | 10,00 | −0,10 | +0,20 | Min 9,90 · Max 10,20 |
| AC-05 · Cả hai bằng 0 | 10,00 | 0 | 0 | Min 10,00 · Max 10,00 |
| AC-06 · Sai thứ tự | 10,00 | +0,20 | +0,10 | Báo lỗi thứ tự, không trả giới hạn |
| Hai sai lệch âm | 10,00 | −0,20 | −0,05 | Min 9,80 · Max 9,95 |
| Ô dưới bị bỏ trống | 10,00 | Trống | +0,20 | Báo thiếu dữ liệu trước khi gọi hàm |

AC-05 phát hiện lỗi khi dùng điều kiện `>=` thay vì `>`. Trường hợp hai sai lệch âm giúp phát hiện giả định sai rằng Max luôn lớn hơn hoặc bằng danh nghĩa. Dòng cuối kiểm tra bước đọc dữ liệu. Khi được phép viết code, bốn dòng đầu có thể dùng cho Unit Test của phép tính.

## 5. Bài tự làm

Giả sử người thiết kế chuyển sai lệch dưới sang F, giữ nguyên danh nghĩa ở C và sai lệch trên ở E. Bảng mới chỉ dùng cho bài tập. Việc hỗ trợ thêm bố cục chưa thuộc P0.

1. Chỉ ra thao tác có thể làm mất dữ liệu trong `ProcessRow`. Đề xuất cách kiểm tra bảng gốc sau khi xuất.
2. Chọn một bộ số mà hai sai lệch đều dương và khác nhau. Viết Given/When/Then, tính đáp án và giải thích vì sao Min có thể lớn hơn danh nghĩa.
3. Giả sử hai dòng cùng mã và cùng vị trí đo. Một dòng có sai lệch dưới lớn hơn sai lệch trên. Xác định phần nào xử lý cảnh báo mã lặp, phần nào phát hiện lỗi và có được xuất file hay không.

**Bằng chứng để mentor review** gồm bảng phân công trách nhiệm trước và sau khi tách, một ví dụ số có thể tính lại và lý do cho quyết định xuất file. Ghi riêng những điểm còn cần xác nhận về đơn vị, quy ước dấu và làm tròn.
