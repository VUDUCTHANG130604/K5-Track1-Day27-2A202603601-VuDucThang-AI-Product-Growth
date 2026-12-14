<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-3.9%2B-2e548a?style=flat-square">
  <img alt="Buổi" src="https://img.shields.io/badge/th%E1%BB%B1c%20h%C3%A0nh-120%20ph%C3%BAt-1a3355?style=flat-square">
  <img alt="Hình thức" src="https://img.shields.io/badge/c%C3%A1%20nh%C3%A2n-kh%C3%B4ng%20c%E1%BA%A7n%20code-2f8f5b?style=flat-square">
  <img alt="Track" src="https://img.shields.io/badge/AI20K-Track%201%20%C2%B7%20Day%2027-667085?style=flat-square">
</p>

<h3 align="center">Lab ngày 27 · Operating Dashboard<br><em>Đèn nào bật trước cho sản phẩm của bạn? Nhìn con số nào để biết trước khi quá muộn, và nếu nó xấu thì làm gì?</em></h3>

---

> **Một mức cảnh báo không có lý do thì không phải mức cảnh báo. Đó là một điều ước.** Bài chấm **lý do**, không chấm con số: ngưỡng nào cũng có thể đủ điểm nếu lập luận đứng được; ngưỡng không có lý do thì không có điểm, kể cả khi nó đúng. Repo là Public: không đưa dữ liệu khách hàng thật hay thông tin cá nhân của người khác.

Sáng nay bạn thấy một bảng năm ô xanh, và một công ty vẫn có thể chết. Chiều nay sếp hỏi:

> "Tuần nào mình cũng nhìn doanh thu. Em nói xem: mình nên nhìn con số nào để biết trước khi quá muộn, và nếu nó xấu thì làm gì?"

Trong 120 phút, bạn dựng một **Operating Dashboard một trang** cho một sản phẩm AI: chọn đúng **đèn bật trước** của mô hình, **6–8 chỉ số** xếp ba tầng, **ngưỡng có nguồn**, **5 luật xử lý** có vế cấm, và **3 cổng 90 ngày**. Cuối bài, bạn tô màu dashboard bằng số tháng đầu và chỉ ra luật nào sẽ chạy đầu tiên.

**Hình thức: làm cá nhân, nộp link repo của bạn trước 23:59 cùng ngày học.**

**Dành cho ai:** không cần code. Cần Google Sheets hoặc Excel, và một công cụ chat AI (ChatGPT, Claude hoặc Gemini, bản miễn phí là đủ) để **phản biện** bài của bạn. Dùng AI thoải mái, miễn là khai trong AI log. Python 3.9+ (không cài thêm thư viện) và Git chỉ dùng để **tự kiểm trước khi nộp**. [Xem các chặng và điểm tự kiểm](CHECKPOINTS.md).

**Sau buổi học bạn làm được:**
- chốt loại mô hình B2C / B2B / B2B2C theo thực tế hôm nay: ai trả tiền, ai dùng, có chạm được người dùng cuối không;
- phân biệt chỉ số báo sớm, vận hành, kết quả; chọn đèn bật trước và viết thẻ đèn có định nghĩa chặt và cột `predicts`;
- bắt chi phí AI trước khi nó hiện ra ở lãi gộp;
- đặt ngưỡng xanh / vàng / đỏ từ ba nguồn NGÀNH / TỰ TÍNH / TỰ ĐO, suy ngưỡng ngược từ kinh tế đơn vị;
- viết luật NẾU – TRONG – (VÀ) – THÌ – KHÔNG THÌ, có luật ngừng và guardrail;
- đặt cổng 30 / 60 / 90 ngày với FIX / PIVOT / KILL, và đọc số tháng đầu bằng ngưỡng đã commit trước.

## Trước buổi học

1. Tạo repo của bạn theo [hướng dẫn nộp bài](SUBMISSION.md), clone về máy rồi chạy:

```bash
python3 check_setup.py
```

Khi thấy `Sẵn sàng`, máy đã đọc được các file bài làm, chạy được script và có Git.

Trên Windows, chạy trong PowerShell và bật UTF-8 để script in được tiếng Việt; nếu máy dùng lệnh `python`, thay `py` bằng `python`.

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py
```

Không cài Git hay Python? Bạn vẫn làm được bài chỉ bằng trình duyệt: xem [lối chỉ dùng trình duyệt](SUBMISSION.md#lối-chỉ-dùng-trình-duyệt-không-cài-gì). Khi đó bạn tự soát 9 câu cuối [RUBRIC](RUBRIC.md#tự-soi-trước-khi-nộp).

2. Đọc [đề bài, thuật ngữ và cách dùng file](docs/01-overview.md). Mở sẵn **deck Day 27** (lấy ở chỗ lớp phát tài liệu Ngày 27 trên LMS; chưa thấy thì hỏi TA): bạn cần slide **"Bộ chỉ số B2C / B2B / B2B2C"** và các benchmark ngành trong deck.
3. Mở một Google Sheet mới, tạo sẵn 4 tab: `metrics`, `thresholds`, `rules`, `dashboard`. Mở một cửa sổ chat AI, đặt tên **Chat Phản biện**: chat này không viết bài thay bạn; bạn viết trước, rồi dán vào cho nó soi.
4. Làm sản phẩm của chính bạn (bài D): mở lại file Day 24 (giá, chi phí mỗi việc, CAC, runway).

## Lịch buổi học (120 phút)

```mermaid
flowchart LR
    B0["0:00 Mở đầu<br/>chọn bài"] --> T1["0:10 Trạm 1<br/>mô hình"]
    T1 --> T2["0:20 Trạm 2<br/>chỉ số, thẻ đèn"]
    T2 --> T3["0:45 Trạm 3<br/>ngưỡng, commit"]
    T3 --> T4["1:15 Trạm 4<br/>luật xử lý"]
    T4 --> T5["1:45 Trạm 5<br/>cổng, tô màu, nộp"]
```

| Giờ | Phần | Bạn làm ra |
|---|---|---|
| 0:00–0:10 | Mở đầu · [chọn bài A / B / C / D](docs/02-bon-de.md) | README mục 1 |
| 0:10–0:20 | [Trạm 1 · Mô hình](docs/03-tram-1-mo-hinh.md) | [`ngay-27/1-model.md`](ngay-27/1-model.md) |
| 0:20–0:45 | [Trạm 2 · Chỉ số và thẻ đèn](docs/04-tram-2-chi-so.md) | Tab `metrics` → [`ngay-27/2-metrics.csv`](ngay-27/2-metrics.csv) |
| 0:45–1:15 | [Trạm 3 · Ngưỡng](docs/05-tram-3-nguong.md) · **trạm nặng nhất** | [`ngay-27/3-thresholds.md`](ngay-27/3-thresholds.md); **commit trước khi mở Khối 2** |
| 1:15–1:45 | [Trạm 4 · Luật xử lý](docs/06-tram-4-luat.md) · **trạm nặng nhất** | [`ngay-27/4-rules.md`](ngay-27/4-rules.md) |
| 1:45–2:00 | [Trạm 5 · Cổng 90 ngày, tô màu, nộp](docs/07-tram-5-cong-va-dashboard.md) | [`ngay-27/5-dashboard.md`](ngay-27/5-dashboard.md); README mục 2 |
| Trước 23:59 cùng ngày | Hoàn thiện, AI log, tự kiểm, nộp | [`ngay-27/AI_SUPPORT_LOG.md`](ngay-27/AI_SUPPORT_LOG.md); link repo trên LMS |

Giờ tính từ lúc bắt đầu buổi. Giảng viên có thể xê dịch từng mốc, hoặc chạy **bản 90 phút** (xem [docs/01](docs/01-overview.md#bản-90-phút)).

## Thứ tự cần giữ

1. **Mô hình trước, chỉ số sau.** Chọn sai mô hình thì cả dashboard canh nhầm chỗ.
2. **Chỉ số nào cũng phải có `predicts`.** Không nói được nó báo trước cho chỉ số nào, trễ bao lâu, thì bỏ ra hoặc chuyển xuống tầng kết quả.
3. **Ngưỡng nào cũng phải có nguồn:** NGÀNH (kèm ngày kiểm tra), TỰ TÍNH (kèm phép tính) hoặc TỰ ĐO. "Chắc 20% là ổn" không phải nguồn.
4. **Commit ngưỡng TRƯỚC khi mở Khối 2** (số tháng đầu). Coach mở lịch sử commit để kiểm.
5. **Bạn viết trước, AI soi sau.** Mọi phép tính AI đưa ra, tự bấm máy tính lại trước khi chép vào bài.
6. **Không sửa ngưỡng cho đèn xanh.** Tô màu theo ngưỡng đã commit; dashboard toàn xanh là dấu hiệu ngưỡng quá lỏng.

## Cấu trúc repo

| Thư mục, file | Dùng để |
|---|---|
| [`README.md`](README.md) | **Mục 1** thông tin người nộp, **mục 2** 3 dòng trả lời sếp |
| [`ngay-27/`](ngay-27/) | Bài làm: 5 file của 5 trạm và AI log |
| [`docs/`](docs/) | Hướng dẫn từng trạm, bốn bài để chọn, số tháng đầu (Khối 2) |
| [`scripts/`](scripts/) | `tom_tat.py` in tóm tắt dashboard của bạn; `kiem_nop_bai.py` tự kiểm trước khi nộp |
| [RUBRIC.md](RUBRIC.md) · [SUBMISSION.md](SUBMISSION.md) · [CHECKPOINTS.md](CHECKPOINTS.md) | Thang điểm · cách nộp · điểm tự kiểm từng chặng |

## 1. Thông tin người nộp

[Xem bảng điều hành Keeply](ngay-27/5-dashboard.md) · [Tải bản in một trang (PDF)](output/pdf/Keeply-Day27.pdf)

- Họ và tên: Vũ Đức Thắng
- Mã học viên: 2A202603601
- Lớp: L3A
- Bài đã chọn: A · Keeply

| Trạm | Ở đâu |
|---|---|
| 1 · Mô hình | [`ngay-27/1-model.md`](ngay-27/1-model.md) |
| 2 · Chỉ số và thẻ đèn | [`ngay-27/2-metrics.csv`](ngay-27/2-metrics.csv) |
| 3 · Ngưỡng | [`ngay-27/3-thresholds.md`](ngay-27/3-thresholds.md) |
| 4 · Luật xử lý | [`ngay-27/4-rules.md`](ngay-27/4-rules.md) |
| 5 · Cổng và dashboard | [`ngay-27/5-dashboard.md`](ngay-27/5-dashboard.md) |
| AI log | [`ngay-27/AI_SUPPORT_LOG.md`](ngay-27/AI_SUPPORT_LOG.md) |

## 2. Trả lời sếp (3 dòng)

- Đèn bật trước: L1 đo mức giảm giữ chân D30–D60, hiện XÁM vì thiếu D60 dù đợt 3 đã giảm từ 20% xuống 13% trong W4–W6.
- Luật chạy đầu tiên: Luật 1 áp dụng cho 61 khách dùng nặng vì phí AI ước chiếm 85,86% doanh thu nhóm trong tháng đầu, vượt ngưỡng 60%.
- Tôi sẽ KHÔNG: Tăng giá gói 99.000đ của tất cả khách hàng để bù chi phí cho 10% người dùng nặng nhất.

<a id="kiem-tra"></a>

## 3. Kiểm tra quyết định tháng đầu

[Khối 1](docs/02-bon-de.md#bài-a--keeply-b2c) cho đơn giá, chi phí và CAC. [Khối 2](docs/08-khoi-2-so-thang-dau.md#bài-a--keeply-b2c) cho quy mô và hành vi tháng đầu. Các số tiền dưới đây là ước tính, giả định 610 khách trả phí cuối kỳ và 9.000 người miễn phí đại diện cho cả tháng, mọi khách trả phí mua cùng gói và đơn giá Khối 1 áp dụng trong tháng này.

| Đối chiếu | Phép tính | Ý nghĩa |
|---|---|---|
| Nhóm dùng nặng | 610 × 10% = 61 khách. Phí AI 61 × 85.000 = 5.185.000đ trên 61 × 99.000 = 6.039.000đ tiền gói. | L3 ≈ 85,86%, vượt 60% trong 1 tháng. Ưu tiên Luật 1, thử bán thêm phút trong 7 ngày. Đối soát hóa đơn theo nhóm trước khi triển khai thực tế. |
| Toàn bộ khách trả phí | 610 × 28.000 = 17.080.000đ tiền AI, đã bao gồm nhóm nặng. | O3 còn thấp hơn trần 1.000đ nên Luật 2 chưa chạy. G2 = 420.000 ÷ 71.000 ≈ 5,92 tháng. |
| Chi phí gói miễn phí | 9.000 × 2.500 = 22.500.000đ, cao hơn phí AI của toàn bộ khách trả tiền. | Nếu phân bổ đều phí này thì còn (610 × 71.000 − 22.500.000) ÷ 610 ≈ 34.115đ/khách/tháng, cần khoảng 12,31 tháng hoàn vốn. Đây là kịch bản bổ sung, giữ nguyên định nghĩa G2. |
| Khả năng giữ khách trả phí | Không có lịch sử hủy thuê bao theo kênh hoặc dữ liệu 12 tháng. | O2 và G1 chưa có số. Luật 5 chưa chạy. Tài khoản ngừng ghi biên bản vẫn có thể trả phí. |

Chưa có hóa đơn thực tế tách riêng nhóm nặng trong Khối 2. Nếu đơn giá Khối 1 không còn áp dụng, chưa đủ bằng chứng để chạy Luật 1. Khi đó cần đối soát L3, O3 và G2 trước khi ra quyết định.

### Hồ sơ cho ba cổng

Chọn 14/12/2026 làm ngày 0 của kế hoạch. Các báo cáo dưới đây ghi dữ liệu hiện có và bằng chứng cần bổ sung khi tới hạn. Chưa kết luận vượt cổng tương lai.

<a id="ngay30"></a>

**Ngày 30 · 13/01/2027 · Báo cáo kích hoạt.** Trong 12.000 tài khoản mới, 4.080 tạo được biên bản ngay ngày đầu, tương ứng 34%. Chưa có số tách theo tuần. PM xuất số đăng ký và số tạo biên bản thật trong 24 giờ của hai tuần 14–20/12 và 21–27/12. Chỉ tính tuần có mẫu số dương và đủ thời gian theo dõi. Mục tiêu là xác định nền kích hoạt có thể lặp lại.

<a id="ngay60"></a>

**Ngày 60 · 12/02/2027 · Bảng giữ chân.** So sánh các đợt ở cùng độ tuổi theo dữ liệu hiện có.

| Đợt | W4 | W5 | W6 | W7 | Giảm tương đối W4–W6 |
|---|---:|---:|---:|---:|---:|
| 1 | 37% | 36% | 35% | 35% | 5,41% |
| 2 | 34% | 33% | 32% | 32% | 5,88% |
| 3 · sau quảng cáo | 20% | 16% | 13% | Chưa có | 35,00% |

Đợt 3 mất 7 điểm phần trăm, tương đương 35% mức ban đầu. Kiểm tra nguồn quảng cáo của đợt này trước khi tăng ngân sách. W4 và W6 không trùng hai cửa sổ D30 và D60 đã chốt. Chưa đủ hai đợt có số người hoạt động D30 và dữ liệu D60 để kích hoạt Luật 3. Khi tới cổng, PM tính L1 cho nhóm bắt đầu ngày 14/12 từ nhật ký tạo biên bản ở ngày 24–30 và 54–60 sau đăng ký.

<a id="ngay90"></a>

**Ngày 90 · 14/03/2027 · Báo cáo nâng cấp.** Đề cho tỷ lệ dùng thử sang trả phí 5,1%. Dùng trực tiếp con số này cho O1 tháng đầu. Số 610 là số khách trả tiền cuối kỳ, không đại diện cho số giao dịch nâng cấp mới. O1 nằm trong dải vàng và chưa có hai tháng liên tục dưới 5% để chạy Luật 4. Tại cổng, ghép mã đăng ký miễn phí tháng 02/2027 với lần thanh toán thành công đầu tiên cùng tháng, loại hoàn tiền. Mức đúng 5% trượt cổng dù chưa kích hoạt Luật 4.
