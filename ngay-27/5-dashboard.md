# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Đường giữ chân ngừng rơi sau 30 ngày · hiện 19,4%/tuần (Đợt 3, W4→W6) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Đường giữ chân ngừng rơi sau 30 ngày ★ | 19,4%/tuần: Đợt 3 1 − (13 ÷ 20)^(1/2) ≈ 0,194 (Đợt 1: 1,8%, Đợt 2: 2,0%) | ≤ 1,3% / 1,3–2,0% / > 2,0% mỗi tuần | TỰ TÍNH | O2, G1 | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 34%: 4.080 ÷ 12.000 = 0,34 | ≥ 30% / 27–30% / < 27% | TỰ ĐO (mốc tạm) | O1 | XANH |
| BÁO SỚM | L3 | Chi phí AI nhóm dùng nặng ÷ giá gói | Khối 2 không có chi phí AI theo người | ≤ 0,29 / 0,29–0,65 / > 0,65 | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O1 | Dùng thử → trả tiền trong 30 ngày | 5,1% (Khối 2) | > 8,5% / 5–8,5% / < 5% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ rời bỏ người trả tiền mỗi tháng | Tháng đầu, chưa qua kỳ gia hạn | ≤ 5,6% / 5,6–8,5% / > 8,5% | TỰ TÍNH | G1, G2 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI người miễn phí gánh trên mỗi người trả tiền | ≈ 36.885đ: 9.000 × 2.500 ÷ 610 | ≤ 1.000đ / 1.000–36.000đ / > 36.000đ | TỰ TÍNH | G2 | ĐỎ |
| KẾT QUẢ | G1 | Giữ chân người trả tiền sau 12 tháng | Chưa có đợt đủ 12 tháng | > 30% / 21–30% / < 21% | NGÀNH | — | XÁM |
| KẾT QUẢ | G2 | LTV / CAC | Cần churn thật (O2) | ≥ 3 / 1–3 / < 1 | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 2,0%/tuần TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 1.000 người THÌ đóng băng ngân sách quảng cáo, cắt kênh của hai đợt đó, dồn 1 PM + 1 kỹ sư sửa tuần 2–4 KHÔNG THÌ cấm tăng quảng cáo để bù đăng ký mới.
2. ⏹ NẾU O3 > 36.000đ TRONG 1 tháng chốt sổ VÀ ≥ 300 người trả tiền THÌ giới hạn gói miễn phí 3 cuộc × 30 phút, chuyển sang mô hình rẻ, dừng ghi tự động cho tài khoản ngủ 14 ngày KHÔNG THÌ cấm chạy thêm quảng cáo để pha loãng, không xoá hẳn gói miễn phí.
3. ⏹ NẾU L3 > 0,65 TRONG 2 tuần liên tiếp VÀ nhóm nặng ≥ 50 người THÌ giới hạn 20 giờ ghi/tháng, tách gói Pro, dừng tóm tắt lại toàn bộ bằng mô hình lớn KHÔNG THÌ cấm tăng giá chung, không khoá tài khoản người dùng nặng.
4. NẾU O1 < 5% TRONG 2 đợt tháng liên tiếp VÀ mỗi đợt ≥ 2.000 đăng ký THÌ đặt màn hình trả tiền lúc chạm hạn mức 3 cuộc họp, gọi 15 người chạm hạn mức mà không trả KHÔNG THÌ cấm giảm giá dưới 99.000đ.
5. NẾU L2 < 27% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 1.000 đăng ký THÌ đổi bước 1 onboarding thành kết nối lịch và ghi cuộc họp kế tiếp KHÔNG THÌ cấm tính biên bản mẫu vào kích hoạt, không mua thêm lượt cài.

- GUARDRAIL: Khi siết gói miễn phí hoặc đẩy màn hình trả tiền sớm, O1 không dưới 5% và L2 không dưới 27% trong 2 tuần sau thay đổi; khi giới hạn giờ ghi nhóm nặng, O2 không vượt 5,6%/tháng. Vượt thì thay đổi không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2, vì O3 = 9.000 người miễn phí × 2.500đ ÷ 610 người trả tiền ≈ 36.885đ > 36.000đ ngay trong tháng chốt sổ đầu tiên, với 610 ≥ 300 người trả tiền (lãi gộp mỗi người trả tiền còn 71.000 − 36.885 ≈ 34.115đ, hoàn vốn ≈ 12,3 tháng). Luật 1 CHƯA chạy dù L1 đỏ: mới Đợt 3 rơi 19,4%/tuần, Đợt 2 rơi 2,0%/tuần chưa vượt ngưỡng > 2,0%, chưa đủ 2 đợt liên tiếp; nếu đợt kế tiếp còn trên 2,0%/tuần thì Luật 1 chạy.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L3 · Chi phí AI nhóm dùng nặng ÷ giá gói | Đo được theo user_id, lệch ≤ 5% so với hoá đơn tháng 12; và ≤ 0,65 | File chi phí AI theo user_id (log gọi API) đối chiếu hoá đơn nhà cung cấp mô hình tháng 12/2026 | FIX: bật giới hạn 20 giờ ghi/tháng và tách gói Pro (Luật 3), đo lại sau 2 tuần |
| Ngày 60 (12/02/2027) | L1 · Đường giữ chân ngừng rơi sau 30 ngày | Đợt đăng ký tháng 1/2027 rơi ≤ 2,0%/tuần từ W4 tới W8 | Bảng giữ chân theo đợt xuất từ bảng sự kiện "ghi xong biên bản" của app | PIVOT: dừng quảng cáo đại trà, đổi khách mục tiêu sang người họp hằng tuần (quản lý nhóm, freelancer) qua kênh giới thiệu |
| Ngày 90 (14/03/2027) | O2 · Tỷ lệ rời bỏ người trả tiền mỗi tháng | ≤ 8,5%/tháng ở 2 kỳ gia hạn liên tiếp | Báo cáo gia hạn / huỷ gói tháng 1 và 2/2027 từ cổng thanh toán | KILL: dừng 100% chi quảng cáo trả tiền, ngừng bán gói mới qua quảng cáo |

- KILL CRITERIA: Nếu tới 14/03/2027 tỷ lệ rời bỏ người trả tiền vẫn > 8,5%/tháng trong 2 tháng liên tiếp (LTV/CAC < 2), dừng 100% chi quảng cáo trả tiền của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · Chi phí AI nhóm dùng nặng ÷ giá gói | Gắn user_id vào log gọi API (nhận giọng nói + mô hình ngôn ngữ), chia hoá đơn nhà cung cấp theo người, xếp top 10%. Khối 1 ước 85.000 ÷ 99.000 ≈ 0,86, đã trên mức đỏ: đo cái này trước tiên | 13/01/2027 |
| O2 · Tỷ lệ rời bỏ người trả tiền mỗi tháng | Báo cáo gia hạn / huỷ gói từ cổng thanh toán sau kỳ gia hạn đầu tiên của 610 người trả tiền | 14/01/2027 |
| G2 · LTV / CAC | Churn thật từ O2 (ít nhất 2 kỳ gia hạn) và CAC thật theo kênh từ báo cáo quảng cáo | 14/02/2027 |
| G1 · Giữ chân người trả tiền sau 12 tháng | Đợt trả tiền đầu tiên đủ 12 tháng tuổi; trước đó chỉ có thể ngoại suy từ O2 | 14/12/2027 |
