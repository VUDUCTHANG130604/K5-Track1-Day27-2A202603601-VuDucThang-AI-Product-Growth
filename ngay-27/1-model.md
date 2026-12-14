# Trạm 1 · A · Keeply – Ứng dụng AI ghi biên bản họp

Nguồn dữ liệu là [đề A · Keeply, Khối 1](../docs/02-bon-de.md#bài-a--keeply-b2c).

## Ba câu hỏi

- Ai trả tiền: Cá nhân chọn nâng cấp và tự trả 99.000đ/tháng cho tài khoản của mình.
- Ai dùng: Người tham gia cuộc họp dùng Keeply để tạo biên bản. Người dùng miễn phí được ghi 3 cuộc họp mỗi tháng. Khi nâng cấp, chính người dùng trả tiền.
- Chạm người dùng cuối: Không có trung gian. Người dùng tự cài ứng dụng, ghi cuộc họp và nhận biên bản trực tiếp trong Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply thuộc mô hình B2C vì cá nhân tự mua gói tháng, trực tiếp dùng ứng dụng để tạo biên bản và nhận kết quả ngay trong ứng dụng.

## Bộ chỉ số của mô hình: đo được hay chưa

Theo tài liệu Day 27, trang 29–31, **đèn bật trước của Keeply là đường giữ chân sau ngày 30 (L1)**. Cần xem cùng một nhóm người đăng ký có tiếp tục tạo biên bản hay không. Tổng số người dùng vẫn có thể tăng nhờ khách mới trong khi nhóm cũ rời đi.

Bảng dưới đây tách dòng kết quả ở trang 31 thành hai chỉ số và bổ sung O3 từ Khối 1 để kiểm soát chi phí toàn bộ nhóm trả phí. Với Keeply, một lần sử dụng có ích là tạo thành công biên bản cho một cuộc họp thật. Loại tài khoản nội bộ và dữ liệu mẫu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| L1 · Báo sớm · Đường giữ chân sau D30 ★ | Chưa biết cách đo | Chưa rõ nhật ký ứng dụng có lưu đủ 60 ngày hay không. Với cùng nhóm đăng ký, tính tỷ lệ tài khoản tạo biên bản trong 7 ngày kết thúc tại D30 và D60. Giữ nguyên mẫu số là toàn bộ nhóm ban đầu để xem tỷ lệ đã ổn định hay còn giảm. |
| L2 · Báo sớm · Tỷ lệ người mới tạo biên bản ngay ngày đầu | Chưa đo được, làm được trong 2 tuần | Ghép thời điểm đăng ký và lần tạo biên bản đầu tiên theo mã tài khoản. Đếm số tài khoản thành công trong 24 giờ đầu, chia cho số tài khoản mới đã qua đủ 24 giờ. |
| L3 · Báo sớm · Chi phí AI chia cho doanh thu mỗi người trong nhóm dùng nặng | Đo được hôm nay | Theo Khối 1, trong nhóm 10% khách trả phí dùng nhiều nhất, chi phí AI là 85.000đ/người/tháng. Với giá gói 99.000đ/tháng, tỷ lệ là 85.000 ÷ 99.000 ≈ 85,9%. |
| O1 · Vận hành · Tỷ lệ người dùng thử chuyển sang trả tiền | Chưa đo được, làm được trong 2 tuần | Keeply có gói miễn phí 3 cuộc họp/tháng. Đề xuất đo tỷ lệ tài khoản mới bắt đầu ở gói miễn phí có lần thanh toán thành công đầu tiên trong cùng tháng đăng ký. Ghép dữ liệu đăng ký và thanh toán của một tháng đã chốt. |
| O2 · Vận hành · Tỷ lệ khách còn trả phí sau 12 tháng | Chưa biết cách đo | Chưa rõ có nhóm khách nào đã trả phí lần đầu cách đây đủ 12 tháng. Cần lịch sử thuê bao để đếm số khách còn gói trả phí hiệu lực tại mốc 12 tháng, chia cho số khách trả phí lần đầu trong cùng đợt. |
| O3 · Vận hành · Chi phí AI bình quân mỗi khách trả phí | Đo được hôm nay | Khối 1 ghi 28.000đ/người/tháng. Đối soát tổng phí AI của toàn bộ nhóm trả phí, kể cả nhóm dùng nặng, với số khách trả phí trong tháng. |
| G1 · Kết quả · LTV/CAC | Chưa biết cách đo | Khối 1 cho CAC quảng cáo 420.000đ/khách và mục tiêu LTV/CAC ≥ 3. Cần lịch sử gia hạn và chi phí phục vụ của khách đến từ quảng cáo để ước tính lãi gộp vòng đời bình quân rồi chia cho CAC. |
| G2 · Kết quả · Thời gian hoàn vốn CAC ước tính | Đo được hôm nay | Theo Khối 1, lãi gộp sau chi phí AI bình quân là 99.000 − 28.000 = 71.000đ/người/tháng. Hoàn vốn sau 420.000 ÷ 71.000 ≈ 5,92 tháng nếu khách duy trì gói và chi phí ổn định. Chưa phân bổ chi phí người dùng miễn phí. |

Cửa sổ 7 ngày ở L1 và tháng đăng ký ở O1 là đề xuất cho Keeply. Gói miễn phí không giới hạn thời gian nên cần kiểm tra định nghĩa “dùng thử” trước khi so sánh O1 với số liệu ngành. Với G2, mục tiêu riêng của đề A là hoàn vốn trong tối đa 6 tháng.
