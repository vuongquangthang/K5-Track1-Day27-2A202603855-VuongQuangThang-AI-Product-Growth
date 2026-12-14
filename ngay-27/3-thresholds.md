# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

**Khối 1 (bài A · Keeply) dùng cho mọi phép tính dưới đây:** giá 99.000đ/tháng · chi phí AI trung bình 28.000đ/người trả tiền/tháng · 10% dùng nặng nhất 85.000đ/người/tháng · người miễn phí 2.500đ/người/tháng · CAC 420.000đ/người trả tiền · mục tiêu LTV/CAC ≥ 3, hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Đường giữ chân ngừng rơi sau 30 ngày ★ | ≤ 1,3%/tuần từ W4 | 1,3–2,0%/tuần | > 2,0%/tuần | TỰ TÍNH: xem phép tính L1 (mốc đo W4 ≈ D30 tới W8 ≈ D60 theo mức đèn bộ chỉ số B2C, deck Day 27) | Nếu người dùng rơi nhanh hơn 1,3%/tuần thì người trả tiền khó rời chậm hơn 5,6%/tháng, mức tối đa để giữ LTV/CAC ≥ 3; rơi quá 2,0%/tuần tương đương LTV/CAC < 2. |
| L2 | Kích hoạt ngày đầu | ≥ 30% | 27–30% | < 27% | TỰ ĐO: mốc tạm 30% lấy từ mức đèn bộ chỉ số B2C (deck Day 27, kiểm tra 14/12/2026, deck ghi rõ không phải chuẩn ngành); đo 2 chu kỳ tháng từ 14/12/2026, dự kiến có mốc riêng ngày 14/02/2027 | Chưa có số ngành và chưa có lịch sử của Keeply, nên dùng mốc 30% của deck làm mốc tạm; vàng là vùng 10% tương đối dưới mốc (30% × 0,9 = 27%) để một tuần nhiễu không bật đỏ, và thay bằng mốc tự đo sau 2 tháng. |
| L3 | Chi phí AI nhóm dùng nặng ÷ giá gói | ≤ 0,29 | 0,29–0,65 | > 0,65 | TỰ TÍNH: xem phép tính L3 | Ở 0,29 một người dùng nặng vẫn tự hoàn vốn CAC trong 6 tháng; trên 0,65 người đó cần hơn 12 tháng để hoàn vốn, lâu hơn thời gian phần lớn người trả tiền ở lại (RevenueCat: sau 12 tháng dưới 30% còn trả tiền). |
| O1 | Dùng thử → trả tiền trong 30 ngày | > 8,5% | 5–8,5% | < 5% | NGÀNH: RevenueCat 03/2026, đo trên hơn 115.000 app (mức đèn bộ chỉ số B2C, deck Day 27) · kiểm tra 14/12/2026 | Đây là benchmark có nguồn duy nhất cho chuyển đổi của app thuê bao; dưới 5% là nhóm dưới của ngành, nghĩa là CAC trên mỗi người trả tiền sẽ cao hơn 420.000đ đã giả định ở Khối 1. |
| O2 | Tỷ lệ rời bỏ người trả tiền mỗi tháng | ≤ 5,6% | 5,6–8,5% | > 8,5% | TỰ TÍNH: xem phép tính O2 | 5,6%/tháng là mức rời bỏ cao nhất mà LTV vẫn đạt 3 lần CAC theo mục tiêu công ty; trên 8,5% thì LTV/CAC < 2, chỉ cần CAC tăng 50% khi mở rộng quảng cáo là gần hoà vốn. |
| O3 | Chi phí AI người miễn phí gánh trên mỗi người trả tiền | ≤ 1.000đ | 1.000–36.000đ | > 36.000đ | TỰ TÍNH: xem phép tính O3 | Lãi gộp 71.000đ chỉ dư 1.000đ so với mức 70.000đ cần để hoàn vốn trong 6 tháng, nên mọi chi phí miễn phí trên 1.000đ làm trượt mục tiêu; trên 36.000đ thì hoàn vốn quá 12 tháng. |
| G1 | Giữ chân người trả tiền sau 12 tháng | > 30% | 21–30% | < 21% | NGÀNH: RevenueCat 03/2026, đo trên hơn 115.000 app (mức đèn bộ chỉ số B2C, deck Day 27) · kiểm tra 14/12/2026 | Dùng benchmark làm sàn chứ không làm đích: 21% là trung vị của một ngành đang chật vật, nên dưới mức đó là đỏ, và chỉ trên 30% mới xanh. |
| G2 | LTV / CAC | ≥ 3 | 1–3 | < 1 | TỰ TÍNH: xem phép tính G2 (mục tiêu công ty ở Khối 1) | 3 là mục tiêu công ty đã cam kết; dưới 1 nghĩa là mỗi người trả tiền mang về ít lãi gộp hơn tiền quảng cáo bỏ ra để có họ, tức là mất tiền trên mỗi khách. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O2

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- Hoàn vốn đơn giản hôm nay = 420.000 ÷ 71.000 ≈ 5,9 tháng (vừa đủ mục tiêu ≤ 6 tháng)
- Xanh: LTV/CAC ≥ 3 → LTV ≥ 3 × 420.000 = 1.260.000đ
- Số tháng ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Churn tháng tối đa = 1 ÷ 17,75 ≈ 5,6%
- Đỏ: LTV/CAC < 2 → LTV < 2 × 420.000 = 840.000đ → 840.000 ÷ 71.000 ≈ 11,83 tháng → churn > 1 ÷ 11,83 ≈ 8,45% ≈ 8,5%
- Kiểm: ở churn 5,6%, LTV = 71.000 ÷ 0,056 ≈ 1.267.857đ → LTV/CAC = 1.267.857 ÷ 420.000 ≈ 3,0

### L1

- Lấy churn tháng từ phép tính O2: xanh ≤ 5,6%/tháng, đỏ > 8,45%/tháng
- Một tháng ≈ 30,4 ÷ 7 ≈ 4,345 tuần
- Xanh theo tuần = 1 − (1 − 0,056)^(1 ÷ 4,345) ≈ 1 − 0,9867 ≈ 1,3%/tuần
- Đỏ theo tuần = 1 − (1 − 0,0845)^(1 ÷ 4,345) ≈ 1 − 0,9799 ≈ 2,0%/tuần
- Giả định nêu rõ: tốc độ rơi của việc dùng (ghi biên bản) từ W4 trở đi là trần dưới của tốc độ huỷ gói; người không còn ghi biên bản thì sớm muộn không gia hạn. Đây là giả định sẽ kiểm lại sau 2 chu kỳ (so L1 với O2 thật).

### L3

- Mục tiêu hoàn vốn ≤ 6 tháng → lãi gộp tối thiểu mỗi người = 420.000 ÷ 6 = 70.000đ/tháng
- Chi phí AI tối đa để một người tự hoàn vốn trong 6 tháng = 99.000 − 70.000 = 29.000đ
- Xanh = 29.000 ÷ 99.000 ≈ 0,29
- Đỏ: hoàn vốn > 12 tháng → lãi gộp < 420.000 ÷ 12 = 35.000đ → chi phí AI > 99.000 − 35.000 = 64.000đ → 64.000 ÷ 99.000 ≈ 0,65
- Đối chiếu Khối 1 hôm nay: 85.000 ÷ 99.000 ≈ 0,86 (đã trên mức đỏ); một người dùng nặng hoàn vốn sau 420.000 ÷ (99.000 − 85.000) = 30 tháng
- Đóng góp của nhóm nặng vào chi phí trung bình: 0,1 × 85.000 = 8.500đ trong 28.000đ, tức ≈ 30% chi phí AI đến từ 10% người

### O3

- Lãi gộp mỗi người trả tiền trước phần gánh người miễn phí = 99.000 − 28.000 = 71.000đ
- Xanh (vẫn hoàn vốn ≤ 6 tháng): cần còn ≥ 420.000 ÷ 6 = 70.000đ → phần gánh ≤ 71.000 − 70.000 = 1.000đ
- Đỏ (hoàn vốn > 12 tháng): còn < 420.000 ÷ 12 = 35.000đ → phần gánh > 71.000 − 35.000 = 36.000đ
- Quy ra số người miễn phí hoạt động trên mỗi người trả tiền: xanh ≤ 1.000 ÷ 2.500 = 0,4 người; đỏ > 36.000 ÷ 2.500 = 14,4 người

### G2

- LTV/CAC = (71.000 ÷ churn tháng) ÷ 420.000
- Xanh = mục tiêu Khối 1: LTV/CAC ≥ 3 ↔ churn ≤ 5,6% (xem O2)
- Đỏ: LTV/CAC < 1 ↔ 71.000 ÷ churn < 420.000 ↔ churn > 71.000 ÷ 420.000 ≈ 16,9%/tháng: lãi gộp cả đời không trả nổi CAC
