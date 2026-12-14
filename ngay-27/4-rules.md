# Trạm 4 · Quyết định vận hành Keeply

Dùng [ngưỡng đã chốt](3-thresholds.md) và [định nghĩa chỉ số](2-metrics.csv). Đèn đỏ chỉ kích hoạt luật khi đủ thời gian và mẫu. Nếu nhiều luật cùng đủ điều kiện tại một lần chốt, xử lý theo thứ tự 1 → 2 → 3 → 4 → 5. Ưu tiên chi phí trực tiếp đã phát sinh, sau đó đến giữ chân, chuyển đổi và cuối cùng là ước tính vòng đời.

## Luật 1 · L3

- NẾU: L3 > 60% doanh thu của nhóm 10% khách trả phí dùng nhiều nhất.
- TRONG: 1 tháng đã chốt.
- THÌ: Tách nhóm này vào thử nghiệm 7 ngày, hiển thị số phút đã dùng và cho họ chọn gói mua thêm phút trước khi ghi cuộc họp mới.
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho toàn bộ khách để bù chi phí của nhóm dùng nặng.

## Luật 2 · O3 ⏹

- NẾU: O3 > 29.000đ/người/tháng.
- TRONG: 1 tháng đã chốt.
- THÌ: Dừng các lần tạo lại biên bản tự động khi nội dung đầu vào không đổi và đối soát số lượt gọi AI trùng trong 7 ngày.
- KHÔNG THÌ: Không hạ chất lượng nhận dạng giọng nói của tất cả cuộc họp để giảm hóa đơn.

## Luật 3 · L1 ⏹

- NẾU: L1 > 5,63% tính theo mức giảm tương đối của tỷ lệ giữ chân từ D30 đến D60.
- TRONG: 2 đợt đăng ký tuần liên tiếp đã đủ 60 ngày.
- VÀ: Mỗi đợt có ít nhất 100 tài khoản còn hoạt động tại D30.
- THÌ: Dừng quảng cáo thu hút người mới trong 3 tuần và phỏng vấn 5 người đã ngừng tạo biên bản sau D30 ngay tuần đầu.
- KHÔNG THÌ: Không dùng tiền quảng cáo để mua lượt cài thay cho số khách vừa rời.

## Luật 4 · O1

- NẾU: O1 < 5% tài khoản miễn phí mới nâng cấp trong tháng đăng ký.
- TRONG: 2 tháng liên tiếp.
- VÀ: Mỗi tháng có ít nhất 200 tài khoản miễn phí mới.
- THÌ: Thử trong 7 ngày lời mời nâng cấp sau biên bản thứ ba, giữ một nhóm dùng giao diện cũ để so sánh.
- KHÔNG THÌ: Không thu hẹp hạn mức 3 cuộc họp miễn phí để ép khách thanh toán sớm.

## Luật 5 · G1 ⏹

- NẾU: G1 < 1 lần ở kênh quảng cáo.
- TRONG: 2 tháng liên tiếp.
- VÀ: Mỗi tháng có ít nhất 100 khách trả phí đầu kỳ thuộc kênh và có dữ liệu gia hạn đầy đủ.
- THÌ: Đóng băng ngân sách thu hút khách mới qua kênh này trong 14 ngày và đối soát chi phí mua khách với lịch sử gia hạn.
- KHÔNG THÌ: Không cộng doanh thu chưa trừ phí AI vào LTV để tiếp tục mua khách.

## Guardrail

Khi thử tăng O1, O3 phải ≤ 29.000đ/người/tháng ở nhóm thử nghiệm. Nếu vượt trần, dừng triển khai rộng kể cả khi có thêm khách trả tiền. Khi thiếu O3, chưa kết luận thử nghiệm thành công.

## Kiểm tra trước khi hành động

- L3 và O3 dùng số chốt tháng. Đối chiếu phí AI và tiền gói của đúng tập khách để tránh báo động do ghi nhận lệch tháng. Không cộng chi phí nhóm nặng lần thứ hai.
- L1 cần 100 người ở D30 để mỗi người chỉ làm thay đổi tối đa 1 điểm phần trăm của mức giảm tương đối. O1 cần 200 đăng ký để mốc 5% tương ứng 10 giao dịch. Với G1, 100 khách đầu kỳ giúp một lần hủy chỉ tác động tối đa 1 điểm phần trăm lên tỷ lệ rời gói. Đây là điều kiện vận hành đề xuất, chưa phải kiểm định thống kê.
- Kiểm tra riêng tuần lễ và ngày đăng ký cuối tháng. Giữ nguyên mẫu số kể cả khi khách rời. Với hai tháng khuyến mãi khác nhau, lưu kết quả từng tháng thay vì gộp để làm đẹp số.
- Khi luật 3 và 5 cùng chạy, áp dụng thời hạn dừng dài hơn cho phần quảng cáo trùng nhau. Không cộng dồn hai thời hạn.
