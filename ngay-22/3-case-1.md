# 3 · Case study 1 — iTutorGroup: phần mềm tuyển gia sư tự loại ứng viên lớn tuổi

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup (công ty dạy tiếng Anh trực tuyến) · phần mềm tiếp nhận và sàng lọc hồ sơ ứng viên gia sư (recruiting software) |
| 2. Thời gian, địa điểm / bối cảnh | EEOC (Ủy ban Cơ hội Việc làm Bình đẳng Hoa Kỳ) khởi kiện năm 2022, hai bên dàn xếp tháng 8/2023 · Mỹ · tuyển gia sư dạy tiếng Anh online từ xa |
| 3. AI được dùng để làm gì | Thuật toán của phần mềm đọc thông tin trong hồ sơ ứng tuyển (có ngày sinh) và tự động từ chối hồ sơ trước khi có người tuyển dụng xem |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Theo cáo buộc của EEOC, phần mềm được lập trình để tự loại ứng viên nữ từ 55 tuổi và nam từ 60 tuổi. Công ty phủ nhận nhưng đồng ý trả tiền dàn xếp. Vụ kiện và dàn xếp: đã xảy ra. Hành vi phân biệt tuổi: cáo buộc, công ty không thừa nhận |
| 5. Số liệu có nguồn | 365.000 USD tiền dàn xếp vụ kiện [1] <br> Ngưỡng tự loại: nữ từ 55 tuổi, nam từ 60 tuổi [1] <br> Hơn 200 ứng viên gia sư bị phần mềm từ chối vì lý do này, theo EEOC [1] <br> Một ứng viên nộp lại sau khoảng 1 ngày với hồ sơ y hệt nhưng ngày sinh trẻ hơn thì được mời phỏng vấn [1] |
| 6. Nguồn | [1] Tutoring firm settles claim alleging its recruiting algorithm screened out applicants over 60 · HR Dive (Kate Tornone) · 10/08/2023 · https://www.hrdive.com/news/AI-age-bias-recruiting-eeoc-suit/690556/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** EEOC cáo buộc phần mềm tự loại nữ từ 55 tuổi và nam từ 60 tuổi, hơn 200 người bị từ chối; iTutorGroup đồng ý trả 365.000 USD và phải công bố thông báo, xây chính sách chống phân biệt và kênh khiếu nại, đào tạo quản lý, báo cáo cho EEOC [1]. **Nhận định của tôi:** điều tôi thấy đáng lo nhất là lỗi này rất đơn giản mà vẫn chạy được: chỉ cần một ngưỡng tuổi cài sẵn, không cần mô hình phức tạp. Vì hồ sơ bị từ chối ngay khi nộp, không có bước nào để người thật nhìn thấy, nên lỗi chỉ lộ ra khi chính ứng viên tự thử đổi ngày sinh. Theo tôi, doanh nghiệp tuyển dụng không nên để hệ thống tự gửi thư từ chối, và nên định kỳ thử nộp các hồ sơ giống hệt nhau, chỉ khác tuổi, để tự kiểm (đây là suy luận của tôi; nguồn không nói công ty có kiểm như vậy). **Chưa có bằng chứng:** phần mềm có dùng machine learning hay chỉ là quy tắc cứng (nguồn chỉ gọi là "algorithm", "software"); ai đặt ngưỡng tuổi và đặt từ khi nào; tổng số hồ sơ đã đi qua phần mềm; công ty không thừa nhận vi phạm và cho rằng gia sư là người làm tự do, không phải nhân viên [1]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ngay khi ứng viên gia sư bấm nộp hồ sơ, phần mềm đọc ngày sinh và tự động từ chối, trước khi bất kỳ người tuyển dụng nào mở hồ sơ |
| 2. Stakeholder bị ảnh hưởng | Ứng viên nữ từ 55 tuổi và nam từ 60 tuổi (không dùng phần mềm, chỉ bị phần mềm chấm); nhân viên tuyển dụng và quản lý của iTutorGroup; công ty iTutorGroup; học viên của công ty |
| 3. Failure mode | Thiên lệch (bias / fairness) — căn cứ: phần mềm "automatically reject female applicants age 55 or older and male applicants age 60 or older" [1]. Không chuyển người (escalation failure, giả thuyết) — nguồn mô tả ứng viên "was immediately rejected" [1], không thấy bước người xem lại trước khi từ chối |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: lỗi bắt đầu ở quy tắc nghiệp vụ được cấu hình trong hệ thống (gần lớp system message / quy tắc), cộng thêm thiếu safety system chặn việc loại hồ sơ theo đặc điểm được pháp luật bảo vệ như tuổi, vì nguồn mô tả phần mềm được lập trình sẵn ngưỡng tuổi [1] chứ không nói model học sai từ dữ liệu |
| 5. Harm xảy ra là gì? | Ứng viên lớn tuổi: bị loại và mất cơ hội phỏng vấn chỉ vì tuổi (cáo buộc của EEOC với hơn 200 người [1]; công ty phủ nhận). Nhân viên tuyển dụng: không nhìn thấy các hồ sơ bị loại nên không thể can thiệp (nguy cơ). iTutorGroup: trả 365.000 USD và chịu nghĩa vụ báo cáo cho EEOC (đã xảy ra [1]); mất uy tín với ứng viên (nguy cơ). Học viên: mất cơ hội học với gia sư nhiều kinh nghiệm (nguy cơ, suy luận của tôi) |
| 6. Harm lens | Opportunity loss (mất cơ hội việc làm) · Dignity loss (bị loại vì tuổi) · Financial loss (với công ty) |
| 7. Severity | Cao: nguồn mô tả hồ sơ bị "automatically reject" theo tuổi [1], tức chặn hẳn cơ hội việc làm chứ không chỉ hạ điểm |
| 8. Scale | Hơn 200 ứng viên gia sư bị từ chối, theo cáo buộc của EEOC [1] |
| 9. Probability | Rất cao với nhóm nữ từ 55 tuổi và nam từ 60 tuổi: quy tắc tự loại toàn bộ nhóm này, và một ứng viên nộp lại hồ sơ y hệt với ngày sinh trẻ hơn thì được mời phỏng vấn [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity, Scale, Probability dẫn từ bài HR Dive [1]. Probability chỉ áp cho nhóm trong ngưỡng tuổi vì đây là quy tắc cứng, không phải xác suất thống kê trên toàn bộ ứng viên. Frequency chưa đủ dữ liệu vì nguồn không nêu phần mềm chạy trong bao lâu và mỗi tháng nhận bao nhiêu hồ sơ |
