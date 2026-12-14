# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Một cá nhân tự bấm thanh toán gói tháng 99.000đ trong app (cổng thanh toán của app); hôm nay không có doanh nghiệp nào ký hợp đồng, không có đối tác chia doanh thu.
- Ai dùng: Chính người trả tiền đó: họ tự cài app, tự cho Keeply nghe cuộc họp của mình và tự đọc biên bản. Người dùng miễn phí (3 cuộc họp/tháng) cũng là cá nhân, cùng kiểu người với người trả tiền.
- Chạm người dùng cuối: Không có trung gian. Keeply chạm trực tiếp người dùng qua app của mình: tài khoản, dữ liệu sử dụng (mỗi cuộc họp, mỗi biên bản) và thương hiệu Keeply đều nằm trước mặt người dùng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ từng cá nhân trả gói 99.000đ/tháng, người dùng chính là người trả tiền, và chúng tôi chạm họ trực tiếp qua app Keeply của mình mà không qua doanh nghiệp hay đối tác trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

Sáu dòng đầu là bộ chỉ số B2C trong deck Day 27; hai dòng cuối tôi thêm vì Khối 1 cho thấy chúng quyết định kinh tế đơn vị.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa ★ | Đo được hôm nay | Bảng sự kiện của app: sự kiện "ghi xong biên bản" theo user_id và ngày đăng ký → dựng bảng giữ chân theo đợt, theo tuần |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện của app: giờ đăng ký và giờ ghi xong biên bản đầu tiên của từng tài khoản |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Chưa đo được, làm được trong 2 tuần | Khối 1 mới có số trung bình 85.000đ của 10% nặng nhất. Cần gắn user_id vào log gọi API (nhận giọng nói + mô hình ngôn ngữ) để chia hoá đơn nhà cung cấp mô hình theo từng người, rồi xếp hạng theo tháng |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Cổng thanh toán của app (giao dịch đầu tiên) ghép với bảng tài khoản (ngày đăng ký gói miễn phí). Keeply không có "dùng thử" riêng: tính gói miễn phí là dùng thử |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Chưa có đợt trả tiền nào đủ 12 tháng tuổi. Ngoại suy từ churn của 1–2 tháng đầu sai số rất lớn (đường rời bỏ chưa phẳng), nên hôm nay tôi chưa có cách ước đáng tin; phải chờ dữ liệu gia hạn thật |
| LTV / CAC · thời gian hoàn vốn (Day 24) | Chưa đo được, làm được trong 2 tuần | CAC 420.000đ có ở Khối 1 và báo cáo quảng cáo; lãi gộp 71.000đ/người/tháng tính từ Khối 1. LTV cần churn tháng thật: cần xuất báo cáo gia hạn từ cổng thanh toán sau chu kỳ gia hạn đầu tiên; trong 2 tuần dựng sẵn công thức trên bảng gia hạn |
| Tỷ lệ rời bỏ người trả tiền mỗi tháng (thêm) | Chưa đo được, làm được trong 2 tuần | Cần báo cáo gia hạn / huỷ gói từ cổng thanh toán; có số sau khi đợt trả tiền đầu tiên qua kỳ gia hạn 30 ngày |
| Chi phí AI người miễn phí gánh trên mỗi người trả tiền (thêm) | Đo được hôm nay | Khối 1: chi phí AI 2.500đ/người miễn phí/tháng; số người miễn phí và trả tiền cuối tháng lấy từ bảng tài khoản |
