# 3 · Case study 1 — Rytr tạo nội dung đánh giá sản phẩm

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Rytr LLC, tính năng **Testimonial & Review** của trợ lý viết nội dung Rytr.me. [1] |
| 2. Thời gian, địa điểm / bối cảnh | Hoa Kỳ. Rytr cung cấp tính năng từ tháng 4/2021. FTC công bố cáo buộc để lấy ý kiến vào tháng 9/2024 và ban hành lệnh theo thỏa thuận vào tháng 12/2024. Ngày 22/12/2025, FTC mở lại vụ việc và hủy lệnh. [1][2] |
| 3. AI được dùng để làm gì | Tạo văn bản đánh giá sản phẩm hoặc dịch vụ từ đầu vào ngắn như tiêu đề và từ khóa. Người dùng có thể sao chép bản nháp để đăng trên trang khác. Đây là công cụ tạo nội dung bằng AI. [1, đoạn 4–8] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đầu ra được ghi nhận.** Hồ sơ FTC đưa ví dụ người dùng chỉ nhập thông tin chung về việc sửa mái nhà, nhưng Rytr viết như khách hàng từng thuê dịch vụ và thêm chi tiết rằng nhà thầu đã xử lý toàn bộ giấy tờ bảo hiểm. [1, đoạn 11] **Nguy cơ.** Nếu bản nháp được đăng như đánh giá thật, người đọc có thể dựa vào một trải nghiệm thiếu căn cứ để quyết định mua hoặc thuê dịch vụ. [1, đoạn 14] |
| 5. Số liệu có nguồn | Tính từ khi tính năng ra mắt vào tháng 4/2021, có **24 thuê bao** tạo **hơn 10.000 bản đánh giá mỗi thuê bao**, theo hồ sơ Rytr được FTC trích dẫn. Riêng tháng 12/2022, **một thuê bao** tạo **hơn 39.200 bản đánh giá** về túi và đồng hồ nhái hàng hiệu. Các con số đo lượng nội dung được tạo. [1, đoạn 6 và 13] |
| 6. Nguồn | [1] [*In the Matter of Rytr LLC — Complaint*](https://www.ftc.gov/system/files/ftc_gov/pdf/2323052c4806rytrfinalcomplaint.pdf) · U.S. Federal Trade Commission · ban hành 16/12/2024.<br>[2] [*Order Reopening and Setting Aside Order*](https://www.ftc.gov/system/files/ftc_gov/pdf/Rytr-Order.pdf) · U.S. Federal Trade Commission · 22/12/2025. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận.** Hồ sơ FTC ghi ví dụ đầu ra và số lượng bản đánh giá được tạo theo dữ liệu Rytr. Năm 2025, FTC hủy lệnh sau khi kết luận các tình tiết nêu trong hồ sơ chưa đủ căn cứ để xác định Rytr vi phạm luật. [1][2]<br>**Nhận định của tôi.** Khi công cụ viết ở ngôi thứ nhất và thêm chi tiết cụ thể, người đọc có thể hiểu đó là lời kể từ trải nghiệm thật. Nguy cơ trở thành tác hại nếu người đăng giữ các chi tiết ấy và người đọc dựa vào chúng để quyết định mua hàng.<br>**Chưa có bằng chứng.** Hồ sơ dẫn ở đây chưa xác nhận bản nào trong số đó đã được đăng như đánh giá giả, có bao nhiêu người đọc hoặc ai chịu thiệt hại. [2, mục III.A] |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Rytr trả về bản đánh giá ở ngôi thứ nhất, có chi tiết về dịch vụ mà người dùng chưa cung cấp. Đây là lúc bản nháp sẵn sàng được sao chép lên trang đánh giá như lời kể của khách hàng. [1, đoạn 6–11] |
| 2. Stakeholder bị ảnh hưởng | Người mua đọc đánh giá để chọn hàng hóa hoặc dịch vụ và doanh nghiệp cạnh tranh dựa vào phản hồi thật. Cả hai nhóm đều có thể bị ảnh hưởng dù chưa từng dùng Rytr. [1, đoạn 14] |
| 3. Failure mode | **Bịa thông tin (hallucination).** Rytr bổ sung chi tiết nhà thầu xử lý toàn bộ giấy tờ bảo hiểm vào bản đánh giá, trong khi đầu vào chỉ nêu chủ đề sửa mái nhà. Chi tiết đó thiếu căn cứ từ đầu vào. [1, đoạn 11] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. **Giả thuyết: lớp system message và grounding.** Tính năng có thể chưa ràng buộc bản đánh giá vào trải nghiệm hoặc thông tin mà người dùng cung cấp, vì đầu ra tự thêm chi tiết về giấy tờ bảo hiểm. Hồ sơ mô tả đầu vào và đầu ra, còn cơ chế ràng buộc nội bộ chưa được công bố. [1, đoạn 6–11] |
| 5. Harm xảy ra là gì? | **Người mua (nguy cơ):** tin rằng nhà thầu đã cung cấp dịch vụ cụ thể rồi chi tiền dựa trên kỳ vọng sai. **Doanh nghiệp cạnh tranh (nguy cơ):** mất khách nếu đối thủ được hưởng lợi từ đánh giá tạo ra vẻ đáng tin cậy. Hồ sơ ghi nhận đầu ra có chi tiết thiếu căn cứ. Thiệt hại của hai nhóm vẫn chưa được xác nhận. [1, đoạn 14][2, mục III.A] |
| 6. Harm lens | **Misinformation** (thông tin sai lệch về trải nghiệm khách hàng) và **financial loss** (nguy cơ người mua mất tiền hoặc doanh nghiệp mất doanh thu). [1, đoạn 14] |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | **Quy mô tạo nội dung:** 24 thuê bao, mỗi thuê bao tạo hơn 10.000 bản đánh giá kể từ khi tính năng ra mắt. [1, đoạn 13] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | **Tần suất tạo nội dung quan sát được:** một thuê bao tạo hơn 39.200 bản đánh giá trong tháng 12/2022. [1, đoạn 13] |
| 11. Vì sao? | **Severity:** quyết định hủy lệnh của FTC chỉ ra hồ sơ chưa xác định trường hợp đánh giá sai nào do Rytr tạo đã thực sự được dùng. Hồ sơ chưa ghi nhận thiệt hại của người mua để đánh giá mức độ. [2, mục III.A, tr. 4] **Scale:** hồ sơ đo số thuê bao và số bản đánh giá được tạo. Để xác định phạm vi tác hại cần biết các bản nào đã được đăng và có bao nhiêu người chịu ảnh hưởng. [1, đoạn 13][2, mục III.A] **Probability:** thiếu dữ liệu nối bản nháp với bài đăng, người đọc và kết quả mua hàng, nên chưa thể ước tính xác suất một bản nháp dẫn đến thiệt hại. [2, mục III.A, tr. 4] **Frequency:** số liệu mô tả một thuê bao trong một tháng. Để đánh giá tần suất tác hại cần có dữ liệu đăng tải và hậu quả theo thời gian. [1, đoạn 13][2, mục III.A] |
