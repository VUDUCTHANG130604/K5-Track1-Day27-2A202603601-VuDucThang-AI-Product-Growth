# Nhật ký hỗ trợ AI

Người học cung cấp slide lớp, yêu cầu hoàn thiện và kiểm tra lần lượt từng trạm, chọn chỉ commit tại máy. AI trực tiếp soạn nội dung và chạy các phép kiểm dưới đây. Nhật ký chỉ ghi các thao tác đã thực hiện.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Trạm 1 · Phân loại Keeply và lập bảng ban đầu | AI soạn bản nháp theo đề A khi chưa có slide. | AI đối chiếu người trả tiền, người dùng và kênh tiếp cận với Khối 1. Bảng 13 chỉ số ban đầu là đề xuất của AI. |
| Trạm 1 · Đối chiếu bộ chỉ số B2C | Người học cung cấp slide Day 27. AI rà soát trang 29–34 và sửa bảng theo trang 31. | AI thay chỉ số quay lại tuần hai bằng đường giữ chân sau D30 vì dữ liệu tuần hai chưa cho biết tỷ lệ giữ chân có ổn định sau một tháng hay không. AI kiểm lại tỷ lệ chi phí nhóm dùng nặng và thời gian hoàn vốn bằng Python. |
| Trạm 2 · Chốt bộ chỉ số | AI viết CSV và bổ sung O3. | AI kiểm tra 11 cột, mã chỉ số, quan hệ dự báo và độ trễ. Loại đề xuất ban đầu dùng riêng phí AI bình quân vì có thể bỏ sót nhóm nặng. Giữ L3 và O3 để kiểm tra cả hai nhóm. |
| Trạm 3 · Suy ngưỡng | AI dùng số liệu đề A và slide 4, 29–31, 34. | AI tính lại trần 29.000đ, thời gian hoàn vốn, tỷ lệ chi phí và LTV bằng Python. Kiểm tra các giá trị dưới, bằng và trên mỗi mốc. Loại cách lấy 30% làm mốc kích hoạt tuyệt đối vì slide so với mức nền của sản phẩm. |
| Trạm 3 · Thứ tự làm bài | AI commit cục bộ ngưỡng ở `1efe0e1`. | Script xác nhận đã commit ngưỡng khi dashboard còn trống. Theo lựa chọn của người học, không push. Khối 2 được đọc sau khi commit cả ngưỡng và luật. |
| Trạm 4 · Thử luật | AI viết 5 luật và mô phỏng điều kiện. | Thử đúng biên, vượt ngưỡng, thiếu mẫu và thiếu chu kỳ. Tại mức L3 đúng 60% chưa chạy Luật 1. Khi O1 dưới 5% mới một tháng chưa chạy Luật 4. |
| Trạm 5 · Tô màu và kiểm tra quyết định | AI đối chiếu Khối 2 với ngưỡng đã chốt, tính chi phí theo đơn giá Khối 1. | Loại cách dùng W4–W6 làm D30–D60 vì sai cửa sổ quan sát. Không dùng 610 khách cuối kỳ làm tử số nâng cấp. Tách kịch bản tính thêm phí gói miễn phí khỏi G2 để giữ nguyên định nghĩa. |
| Trạm 5 · Kiểm tra cổng | AI chạy script của lớp và đọc lại rubric. | Script cảnh báo nhầm chữ “tỷ” ở cổng 30 ngày. AI ghi rõ chỉ số là số tuần có dữ liệu kích hoạt và giữ nguyên yêu cầu hai tuần. |
| Bản in và kiểm tra cuối | AI trình bày lại dashboard trên một trang A4 kèm biểu đồ W4–W7. | AI kiểm tra hình ảnh từng phần, sửa chỗ che Luật 5, đối chiếu màu, số liệu, ngày và nguồn với các tệp đã commit. |
