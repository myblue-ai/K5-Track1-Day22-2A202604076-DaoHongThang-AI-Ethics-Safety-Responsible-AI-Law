# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Chưa xác định (sẽ cập nhật)
- Thành viên và ngành: Đào Hồng Thắng — HR / tuyển dụng; Hoàng Nhật Minh — Y tế / symptom checker / health assistant

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Đào Hồng Thắng — case 1 iTutorGroup) | Cao: AI tự chấm, xếp hạng hoặc loại hồ sơ trước khi có người xem, chạm trực tiếp tới cơ hội việc làm và thu nhập; ứng viên không biết lý do bị loại nên khó phản đối. Tuyển dụng không nằm trong danh mục QĐ 33/2026, mức Cao là đánh giá của Thắng | Opportunity loss · Dignity loss | Giả thuyết: quy tắc nghiệp vụ cài trong phần mềm (gần lớp system message / quy tắc) và thiếu safety system chặn việc loại hồ sơ theo tuổi; nguồn chỉ nói phần mềm được lập trình ngưỡng tuổi | Cao: recruiter xem lại mọi hồ sơ bị AI loại hoặc xếp cuối trước khi gửi thư từ chối, có quyền gạt và ghi lý do; không cho tự động từ chối ngay khi nộp; nhân sự và pháp chế kiểm tỷ lệ đậu theo nhóm tuổi, giới mỗi quý |
| Y tế / symptom checker / health assistant (Hoàng Nhật Minh — case 1 Epic Sepsis Model) | Cao: gợi ý của AI thực chất quyết định có đi khám, cấp cứu hay được ưu tiên chăm sóc; quyền lợi bị ảnh hưởng là sức khỏe và tính mạng, nhiều tác hại không đảo ngược được; người bệnh không thấy điểm số và lý do. Y tế nằm trong 6 lĩnh vực rủi ro cao của QĐ 33/2026 | Injury · Financial loss · Misinformation | Model (có căn cứ: nghiên cứu đo AUC 0,63, độ nhạy 33%, PPV 12%). Giả thuyết: lệch dữ liệu giữa dữ liệu huấn luyện và người bệnh thực tế; safety system / quy trình triển khai (ngưỡng điểm, không kiểm hiệu năng tại chỗ) | Cao, bắt buộc với mọi output dẫn tới hành động lâm sàng: bác sĩ, điều dưỡng có chứng chỉ duyệt trước khi điểm rủi ro được dùng để ưu tiên, kê đơn, cho xuất viện; chatbot phải chuyển ngay sang người thật khi có dấu hiệu nguy hiểm; bác sĩ duyệt nội dung trước triển khai và rà soát mẫu hội thoại định kỳ |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều Cao, nhưng Y tế high stakes hơn HR: sai trong y tế chạm tới sức khỏe, tính mạng và thường không đảo ngược được, còn sai trong tuyển dụng làm mất cơ hội việc làm nhưng ứng viên còn có thể khiếu nại, kiện để sửa. Y tế cũng nằm trong danh mục rủi ro cao của QĐ 33/2026, tuyển dụng thì không | Epic Sepsis Model (Minh — Y tế): bỏ sót 67% ca nhiễm trùng huyết · iTutorGroup (Thắng — HR): hơn 200 ứng viên bị loại, sau đó dàn xếp 365.000 USD |
| Harm nào hay lặp lại? | Opportunity loss và Dignity loss lặp lại ở cả hai ngành, và đều đi cùng failure mode thiên lệch: một nhóm người (lớn tuổi, da đen) bị hệ thống đánh giá thấp hơn nên mất cơ hội việc làm hoặc mất cơ hội được chăm sóc. Riêng Y tế có thêm Injury mà HR không có | iTutorGroup (Thắng — HR) · Mobley v. Workday (Thắng — HR) · thuật toán rủi ro sức khỏe Optum (Minh — Y tế) |
| Layer nào hay bắt đầu lỗi? | Không chỉ ở model. Layer Model chỉ có căn cứ ở các nghiên cứu đo trực tiếp output của mô hình. Ở các sự cố triển khai thật, cả hai người đều chỉ có giả thuyết, và giả thuyết chung là safety system / quy tắc triển khai: thiếu bước chặn hoặc chuyển người trước khi kết quả AI thành quyết định. Bàn chỉ có 2 ngành và phần lớn layer là giả thuyết, nên kết luận này cũng là giả thuyết | Model có căn cứ: Epic Sepsis Model (Minh — Y tế), nghiên cứu UW về LLM xếp hạng CV (Thắng — HR) · Safety system / quy tắc là giả thuyết: iTutorGroup (Thắng — HR), chatbot Tessa của NEDA (Minh — Y tế) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần chặt hơn: phải có bác sĩ duyệt trước mọi hành động lâm sàng, và chatbot phải chuyển sang người thật ngay khi gặp ca nguy hiểm, vì sai một lần có thể không sửa lại được. HR cũng cần người xem lại trước khi từ chối, vì ứng viên bị loại tự động không biết để phản đối. Điểm chung của cả hai: không để AI tự ra quyết định cuối cùng mà không có người kiểm | Chatbot Tessa của NEDA (Minh — Y tế): khuyên giảm cân cho người rối loạn ăn uống, đúng lúc đường dây nóng do người vận hành sắp bị thay · Epic Sepsis Model (Minh — Y tế) · iTutorGroup (Thắng — HR): hồ sơ bị từ chối ngay lập tức, không có người xem |
