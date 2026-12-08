# 5 · Case study 3 (nếu có) — Nghiên cứu University of Washington: LLM xếp hạng CV lệch theo chủng tộc và giới

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | University of Washington (nhóm nghiên cứu của Kyra Wilson và Aylin Caliskan) · ba mô hình ngôn ngữ lớn (LLM) của Mistral AI, Salesforce và Contextual AI, được thử làm công cụ xếp hạng CV |
| 2. Thời gian, địa điểm / bối cảnh | Nghiên cứu trình bày ngày 22/10 tại hội nghị AAAI/ACM về Trí tuệ nhân tạo, Đạo đức và Xã hội ở San Jose (Mỹ); UW News đăng ngày 31/10/2024 · thí nghiệm mô phỏng bước sàng lọc CV trong tuyển dụng, dùng CV và tin tuyển dụng thật |
| 3. AI được dùng để làm gì | Đọc CV và tin tuyển dụng, rồi xếp hạng CV nào phù hợp hơn với vị trí, giống bước lọc hồ sơ tự động của nhà tuyển dụng |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Khi giữ nguyên nội dung CV và chỉ đổi tên ứng viên, các mô hình ưu tiên tên gắn với người da trắng và nam giới. Đây là nguy cơ được phân tích bằng thí nghiệm, không phải sự cố đã xảy ra với ứng viên thật |
| 5. Số liệu có nguồn | Hơn 550 CV thật và hơn 500 tin tuyển dụng thật thuộc 9 nghề [1] <br> 120 tên gắn với nam và nữ da trắng, da đen được thay vào CV [1] <br> Hơn 3 triệu phép so sánh giữa CV và tin tuyển dụng [1] <br> Tên gắn với người da trắng được ưu tiên 85% số lần, tên gắn với người da đen 9% [1] <br> Tên nam được ưu tiên 52% số lần, tên nữ 11% [1] <br> Không lần nào tên nam da đen được ưu tiên hơn tên nam da trắng [1] <br> Tên nữ da đen được ưu tiên 67% số lần so với 15% của tên nam da đen [1] |
| 6. Nguồn | [1] AI tools show biases in ranking job applicants' names according to perceived race and gender · UW News, University of Washington (Stefan Milne) · 31/10/2024 · https://www.washington.edu/news/2024/10/31/ai-bias-resume-screening-race-gender/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** trong hơn 3 triệu phép so sánh, ba LLM ưu tiên tên da trắng 85% so với 9% của tên da đen, tên nam 52% so với 11% của tên nữ, và chưa lần nào ưu tiên tên nam da đen hơn tên nam da trắng [1]. **Nhận định của tôi:** tôi thấy case này đáng chú ý vì các mô hình được thử là LLM đa dụng, loại mà doanh nghiệp nhỏ có thể tự ghép vào quy trình lọc CV mà không qua nhà cung cấp chuyên về tuyển dụng. Thí nghiệm chỉ đổi tên nên độ lệch đến từ mô hình chứ không từ năng lực ứng viên. Xóa tên khỏi CV cũng chưa chắc đủ, vì trường học, nơi ở hay hoạt động ngoại khóa vẫn có thể gợi ra chủng tộc hoặc giới. Theo tôi, ai muốn dùng LLM lọc CV nên tự chạy phép thử đổi tên như vậy trên dữ liệu của mình trước khi dùng thật (đây là suy luận của tôi; nguồn chỉ đo 3 mô hình trong thí nghiệm). **Chưa có bằng chứng:** có nhà tuyển dụng nào đang dùng đúng các mô hình này để lọc ứng viên thật không; có ứng viên thật nào bị loại vì độ lệch này không; tên và phiên bản cụ thể của từng mô hình; kết quả có giữ nguyên với các mô hình khác hoặc với tên thuộc nhóm khác không. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi LLM so từng CV với tin tuyển dụng và quyết định CV nào xếp trên, trước khi recruiter chỉ đọc nhóm CV đầu danh sách |
| 2. Stakeholder bị ảnh hưởng | Ứng viên có tên gắn với người da đen và nữ giới (không dùng công cụ, chỉ bị công cụ chấm); recruiter dùng danh sách đã xếp hạng; doanh nghiệp dùng LLM để lọc CV; công ty phát triển mô hình |
| 3. Failure mode | Thiên lệch (bias / fairness) — căn cứ: cùng một CV, chỉ đổi tên, tên da trắng được ưu tiên 85% so với 9% của tên da đen, tên nam 52% so với 11% của tên nữ [1] |
| 4. Layer bắt đầu lỗi | Model — căn cứ: thí nghiệm giữ nguyên CV và tin tuyển dụng, chỉ đổi tên, nên độ lệch nằm ở cách mô hình đánh giá văn bản [1]. Nguyên nhân sâu hơn nằm ở dữ liệu huấn luyện là giả thuyết, nguồn không phân tích |
| 5. Harm xảy ra là gì? | Ứng viên có tên gắn với người da đen và nữ giới: bị xếp hạng thấp hơn và có thể mất cơ hội phỏng vấn dù CV y hệt (nguy cơ; đây là thí nghiệm, chưa có ứng viên thật bị loại). Recruiter: nhận danh sách đã lệch mà không biết, bỏ lỡ ứng viên phù hợp (nguy cơ). Doanh nghiệp dùng LLM: rủi ro pháp lý về phân biệt đối xử (nguy cơ). Công ty phát triển mô hình: rủi ro uy tín khi mô hình bị dùng sai mục đích (nguy cơ) |
| 6. Harm lens | Opportunity loss (mất cơ hội việc làm) · Dignity loss (bị đánh giá thấp vì tên gắn với chủng tộc, giới) |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Trong điều kiện thí nghiệm: tên da trắng được ưu tiên 85% số lần, tên da đen 9%; tên nam 52%, tên nữ 11%; tên nam da đen chưa lần nào được ưu tiên hơn tên nam da trắng [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Probability dùng tỷ lệ của thí nghiệm [1], nhưng chỉ đúng với 3 mô hình và cách thử của nhóm nghiên cứu, không phải tỷ lệ ngoài đời. Severity chưa đủ dữ liệu vì đây là thí nghiệm, nguồn không mô tả hậu quả với ứng viên thật. Scale chưa đủ dữ liệu vì nguồn không nêu có bao nhiêu doanh nghiệp dùng các mô hình này để tuyển dụng; 550 CV là mẫu thí nghiệm, không phải số người bị ảnh hưởng. Frequency chưa đủ dữ liệu vì không có số liệu về việc sử dụng thực tế theo thời gian |
