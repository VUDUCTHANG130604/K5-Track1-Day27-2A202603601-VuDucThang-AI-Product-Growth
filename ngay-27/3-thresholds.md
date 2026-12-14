# Trạm 3 · Ngưỡng cảnh báo của Keeply

Nguồn gốc là [Khối 1 của đề A](../docs/02-bon-de.md#bài-a--keeply-b2c) và bài giảng Day 27, trang 4, 29–31, 34 và 51. Mục tiêu của Keeply là LTV/CAC ≥ 3 và hoàn vốn trong 6 tháng. Ưu tiên mục tiêu 6 tháng của đề A khi áp dụng cho gói tháng 99.000đ.

Đọc từ trái sang phải theo thứ tự xanh, vàng, đỏ. So sánh trước khi làm tròn. Khoảng có dấu “–” gồm cả hai đầu trừ khi có dấu bất đẳng thức. Thiếu dữ liệu hoặc chưa có mốc thì ghi XÁM.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Mức giảm tương đối D30–D60 | ≤ 0% | > 0% đến 5,63% | > 5,63% | TỰ TÍNH: xem phép tính L1, slide 29 và 31 | Giữ chân đi ngang là mục tiêu, còn mức rơi vượt sức chịu đựng của mô hình trả phí là tín hiệu cần can thiệp. |
| L2 | Kích hoạt 24 giờ | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 29/12/2026 | Chưa có tỷ lệ kích hoạt nền cho khách họp thật nên chưa thể tính mức cải thiện 30% so với nền ở trang 31. |
| L3 | Chi phí AI / doanh thu nhóm nặng | < 30% | 30–60% | > 60% | TỰ TÍNH: xem phép tính L3, quy tắc lớp trang 31 và 34 | Vượt 60% khiến phần lãi của một khách dùng nặng chỉ còn chưa tới 40% giá gói, khó bù CAC trong 6 tháng. |
| O1 | Miễn phí sang trả phí | > 8,5% | 5–8,5% | < 5% | NGÀNH: RevenueCat 03/2026, slide 4 và 31 · kiểm tra 14/12/2026 | Dưới 5% trượt mức tối thiểu ở cổng 90 ngày, còn vượt trung vị dùng thử 8,5% mới đáng thử mở rộng. |
| O2 | Còn trả phí tháng 12 | > 30% | 21–30% | < 21% | NGÀNH: RevenueCat 03/2026, slide 4 và 31 · kiểm tra 14/12/2026 | Dưới 21% đã thấp hơn cả mốc trung vị 21,1% của app AI trong slide, còn trên 30% mới vượt vùng cảnh báo của lớp. |
| O3 | Phí AI mỗi khách trả phí | ≤ 28.000đ | > 28.000đ đến 29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O3 | Chỉ có 1.000đ dư địa mỗi khách mỗi tháng trước khi mất mục tiêu hoàn vốn. |
| G1 | LTV/CAC | ≥ 3 lần | 1 đến < 3 lần | < 1 lần | TỰ TÍNH: xem phép tính G1 | Dưới 1 lần thì lãi gộp cả vòng đời chưa bù nổi tiền quảng cáo, còn 3 lần là mục tiêu đề A. |
| G2 | Hoàn vốn CAC | ≤ 5,92 tháng | > 5,92 đến 6 tháng | > 6 tháng hoặc không hoàn vốn | TỰ TÍNH: xem phép tính G2 | Mốc 5,92 tháng giữ hiệu quả cơ sở, còn quá 6 tháng là trượt cam kết. |

## Phép tính TỰ TÍNH

Đơn vị tiền là đồng. Chỉ trừ chi phí AI của người trả phí. Chưa có tỷ lệ người miễn phí trên người trả phí để phân bổ 2.500đ/người miễn phí/tháng. CAC là của kênh quảng cáo. Khi thiếu số riêng cho kênh, dùng chi phí bình quân làm giả định và ghi rõ đó là ước tính.

### L1

- Mỗi tháng một khách trả phí đóng góp 99.000 − 28.000 = 71.000đ.
- Để đạt G1, lãi vòng đời cần có là 3 × 420.000 = 1.260.000đ.
- Nếu xác suất rời gói mỗi tháng ổn định, mức rời tối đa là 71.000 ÷ 1.260.000 ≈ 5,6349%. Chốt mốc cảnh báo 5,63% cho một khoảng 30 ngày.
- Đặt R30, R60 là phần tài khoản của cùng đợt đăng ký tạo biên bản thật trong 7 ngày kết thúc tại từng mốc. L1 = (R30 − R60) ÷ R30. R60 ≥ R30 thì mức giảm ≤ 0%. Không tính khi thiếu một mốc hoặc R30 bằng 0.
- Đây là giả thuyết cảnh báo sớm. Ngừng dùng app và hủy gói là hai hành vi khác nhau. Kiểm chứng bằng cách nối lịch sử sử dụng với gia hạn của cùng đợt khách. Không lấy L1 thay tỷ lệ hủy gói trong G1.

### L3

- Dùng hai tỷ lệ 0,3 và 0,6 của slide 31 làm mốc quản trị nội bộ cho nhóm 10% dùng nhiều nhất. Kiểm tra sức chịu phí trên giá gói của Keeply.
- Mốc dưới = 99.000 × 0,30 = 29.700đ, gần trần bình quân O3. Ngay tại đó cần cảnh báo vì 420.000 ÷ (99.000 − 29.700) ≈ 6,06 tháng.
- Mốc trên = 99.000 × 0,60 = 59.400đ. Còn 99.000 − 59.400 = 39.600đ, tương ứng 420.000 ÷ 39.600 ≈ 10,61 tháng. Vượt mức này phải xử lý riêng nhóm nặng theo slide 34.
- Kiểm tra Khối 1 cho nhóm nặng với cùng giá gói, 85.000 ÷ 99.000 ≈ 85,86%. Chi phí này đã nằm trong bình quân 28.000đ.

### O3

- Lãi gộp tối thiểu để hoàn vốn đúng hạn = 420.000 ÷ 6 = 70.000đ/tháng.
- Trần phí AI = 99.000 − 70.000 = 29.000đ/người/tháng.
- Dư địa so với mức Khối 1 = 29.000 − 28.000 = 1.000đ. Giữ mức gốc là xanh, phần dư địa là vàng.

### G1

- Với lãi gộp cơ sở 71.000đ/tháng, hòa vốn quảng cáo khi LTV = 420.000 × 1 = 420.000đ, tức 420.000 ÷ 71.000 ≈ 5,92 tháng trả phí.
- Mục tiêu LTV = 420.000 × 3 = 1.260.000đ, tức 1.260.000 ÷ 71.000 ≈ 17,75 tháng trả phí.
- Khi có tỷ lệ mất thuê bao tháng c > 0, ước tính G1 = (99.000 − O3) ÷ c ÷ 420.000, giả định c và lãi tháng ổn định. Chưa có c đáng tin cậy thì để XÁM.

### G2

- Mức cơ sở = 420.000 ÷ (99.000 − 28.000) ≈ 5,91549 tháng. Chốt ngưỡng xanh 5,92 tháng theo độ chính xác hai chữ số.
- Tại trần O3, 420.000 ÷ (99.000 − 29.000) = 6 tháng. Phí vượt trần thì chuyển đỏ. Nếu phí ≥ giá bán, mỗi tháng không còn lãi để thu hồi CAC.

## Cách kiểm tra các mốc còn lại

- **L2.** Gộp hai tuần đăng ký 14–20/12 và 21–27/12, chờ đủ 24 giờ cho lượt cuối. Tính nền B bằng tổng số tài khoản kích hoạt chia tổng số đủ tuổi. Dự kiến dùng B và 1,30 × B cho kỳ kế tiếp nếu 0 < B ≤ 1/1,30. Ngoài miền này cần thiết kế lại mục tiêu. Không dùng 30% như tỷ lệ kích hoạt tuyệt đối.
- **O1 và O2.** Slide 31 ghi các dải cảnh báo dựa trên RevenueCat tháng 03/2026, hơn 115.000 ứng dụng. Slide 4 dùng mẫu dùng thử và gói năm. Keeply có gói miễn phí lâu dài và bán theo tháng. Dùng hai dải làm tham chiếu ban đầu, tách người đăng ký cuối tháng khi điều tra O1 và hiệu chỉnh sau khi có dữ liệu riêng. Mốc O1 đúng 5% là vàng nhưng vẫn trượt cổng 90 ngày vì slide 51 yêu cầu lớn hơn 5%.
