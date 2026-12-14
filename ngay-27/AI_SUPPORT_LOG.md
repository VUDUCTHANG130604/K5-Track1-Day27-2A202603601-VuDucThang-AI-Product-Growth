# Nhật ký hỗ trợ AI

Tôi chọn bài A, chốt mô hình B2C, chọn bộ 8 chỉ số gồm L3 và O3, tự đọc slide/rubric và đối chiếu dữ liệu đề, tự tính hoặc kiểm lại ngưỡng, đồng thời chọn chỉ commit tại máy, không push. AI hỗ trợ soạn nháp, tính toán độc lập, kiểm tra và phản biện; phần AI soạn được ghi riêng, không nhận là phần tôi tự viết.

| Việc tôi đã làm / quyết định | AI hỗ trợ | Đối chiếu / ghi chú |
|---|---|---|
| Chọn bài A và chốt mô hình B2C | Soạn nháp ban đầu và đề xuất bảng 13 chỉ số khi chưa có slide. | Tôi chọn B2C theo người trả tiền, người dùng và kênh tiếp cận trong Khối 1. |
| Đọc slide/rubric, đối chiếu dữ liệu đề và chọn 8 chỉ số gồm L3, O3 | Rà soát slide Day 27 trang 29–34; hỗ trợ CSV, định nghĩa và kiểm tra 11 cột, mã, quan hệ dự báo, độ trễ. | Tôi chọn bộ chỉ số cuối và giữ L3 cùng O3 để thấy cả chi phí nhóm nặng lẫn chi phí bình quân; không dùng riêng phí AI bình quân. |
| Tự tính hoặc kiểm lại ngưỡng | Tính độc lập trần 29.000đ, thời gian hoàn vốn, tỷ lệ chi phí và LTV bằng Python; thử các giá trị quanh mốc. | Tôi đối chiếu phép tính với mục tiêu Keeply và nguồn trong slide; không dùng 30% làm tỷ lệ kích hoạt tuyệt đối vì phải so với nền sản phẩm. |
| Chọn thứ tự commit | Hỗ trợ kiểm tra lịch sử commit. | Tôi chọn chỉ commit tại máy, không push; ngưỡng được commit ở `1efe0e1` trước khi dashboard có màu. |
| Các phần AI hỗ trợ thêm: luật/guardrail, màu dashboard, cổng và bản in | Soạn 5 luật; mô phỏng điều kiện đúng biên, vượt ngưỡng, thiếu mẫu/chu kỳ; đối chiếu Khối 2 với ngưỡng; trình bày dashboard một trang và biểu đồ W4–W7. | Các phép thử gồm L3 đúng 60% chưa chạy Luật 1, O1 dưới 5% trong một tháng chưa chạy Luật 4. Khi đối chiếu, không dùng W4–W6 thay D30–D60 hoặc 610 khách cuối kỳ làm tử số nâng cấp; tách phí gói miễn phí khỏi G2. |
