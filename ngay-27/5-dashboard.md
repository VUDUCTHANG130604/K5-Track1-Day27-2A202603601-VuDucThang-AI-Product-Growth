# Keeply · Bảng điều hành tháng đầu

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Mức giảm giữ chân D30–D60 · hiện chưa đủ 60 ngày · XÁM. Đợt 3 giảm từ 20% xuống 13% trong W4–W6.

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giảm giữ chân | Thiếu D60 | ≤0% / >0–5,63% / >5,63% | TỰ TÍNH | O2 | XÁM |
| BÁO SỚM | L2 | Kích hoạt 24 giờ | 4.080/12.000 = 34% | Chưa có mốc | TỰ ĐO | O1 | XÁM |
| BÁO SỚM | L3 | Phí AI nhóm nặng / doanh thu | 85/99 ≈ 85,86%¹ | <30% / 30–60% / >60% | TỰ TÍNH | O3 | ĐỎ |
| VẬN HÀNH | O1 | Miễn phí → trả tiền | 5,1% theo đề | >8,5% / 5–8,5% / <5% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Còn trả phí tháng 12 | Chưa đủ 12 tháng | >30% / 21–30% / <21% | NGÀNH | G1 | XÁM |
| VẬN HÀNH | O3 | Phí AI/khách trả phí | 17.080.000/610 = 28.000đ¹ | ≤28.000 / >28.000–29.000 / >29.000đ | TỰ TÍNH | G2 | XANH |
| KẾT QUẢ | G1 | LTV/CAC | Thiếu tỷ lệ hủy | ≥3 / 1 đến <3 / <1 lần | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn | 420/71 ≈ 5,92 tháng¹ | ≤5,92 / >5,92–6 / >6 hoặc không hoàn vốn | TỰ TÍNH | — | XANH |

¹ [Ước tính tháng đầu](../README.md#kiem-tra) theo đơn giá Khối 1 và 610 khách trả phí Khối 2. G2 chưa phân bổ phí AI của 9.000 người miễn phí.

## 5 luật (⏹ = luật ngừng)

1. NẾU L3 >60% TRONG 1 tháng THÌ thử bán thêm phút riêng cho nhóm nặng 7 ngày, KHÔNG THÌ không tăng giá toàn bộ.
2. ⏹ NẾU O3 >29.000đ TRONG 1 tháng THÌ dừng tạo lại tự động cho đầu vào trùng, KHÔNG THÌ không hạ chất lượng nhận dạng.
3. ⏹ NẾU L1 >5,63% TRONG 2 đợt tuần liền đủ D60 VÀ mỗi đợt ≥100 người hoạt động D30 THÌ dừng quảng cáo 3 tuần, hỏi 5 khách đã rời, KHÔNG THÌ không mua lượt cài bù.
4. NẾU O1 <5% TRONG 2 tháng liền VÀ ≥200 đăng ký miễn phí mới/tháng THÌ thử mời nâng cấp sau biên bản thứ 3 trong 7 ngày, KHÔNG THÌ không giảm lượt miễn phí.
5. ⏹ NẾU G1 <1 TRONG 2 tháng liền VÀ ≥100 khách quảng cáo trả phí đầu mỗi tháng đủ lịch sử THÌ đóng băng kênh 14 ngày, KHÔNG THÌ không tính LTV bằng doanh thu.

- GUARDRAIL: Khi tăng O1, chỉ mở rộng nếu O3 nhóm thử nghiệm ≤29.000đ/người/tháng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 vì 61 khách dùng nặng có L3 ước tính 85,86% > 60% trong tháng đầu theo đơn giá đề A.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | Số tuần có đủ dữ liệu kích hoạt L2 | ≥ 2 tuần đầy đủ | [Báo cáo kích hoạt](../README.md#ngay30) | FIX một lần, bổ sung log tạo biên bản |
| Ngày 60 | L1 của đợt đầu | ≤ 0% | [Bảng giữ chân](../README.md#ngay60) | PIVOT sang người họp định kỳ |
| Ngày 90 | O1 tháng gần nhất đã chốt | > 5% | [Báo cáo nâng cấp](../README.md#ngay90) | KILL gói miễn phí đại trà |

- KILL CRITERIA: Ngày 14/03/2027, nếu O1 tháng 02/2027 ≤ 5% thì dừng nhận đăng ký mới cho gói miễn phí đại trà.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Giữ chân | Log tạo biên bản cùng đợt tại D30 và D60 | 12/02/2027 |
| L2 · Mốc kích hoạt | Hai tuần đăng ký đủ 24 giờ theo dõi | 29/12/2026 |
| O2 · Giữ thuê bao | Lịch sử trả phí đến tháng 12 của nhóm đầu | 14/12/2027 |
| G1 · LTV/CAC | Hủy gói của khách quảng cáo trong tháng đủ đầu và cuối kỳ | 01/02/2027 nếu có lượt hủy |
