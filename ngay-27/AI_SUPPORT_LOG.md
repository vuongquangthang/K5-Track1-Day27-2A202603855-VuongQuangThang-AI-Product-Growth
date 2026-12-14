# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5) chạy trong VS Code, có quyền đọc và sửa file của repo. Tôi giao cho AI viết bản nháp cả 5 trạm; tôi chọn bài, cung cấp ảnh bộ chỉ số B2C của deck Day 27, chốt thông tin người nộp, và đọc lại, quyết giữ hay sửa từng phần.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply và chốt loại B2C | Tôi chọn bài; AI viết câu chốt theo ba câu hỏi | Đối chiếu với docs/03: người trả tiền = người dùng, không có trung gian → B2C, khớp ảnh bộ chỉ số B2C tôi đưa |
| Bảng đo được / chưa đo được (Trạm 1) | AI viết từ ảnh bộ chỉ số B2C của deck | Đủ 6 chỉ số trong ảnh, thêm 2 chỉ số (churn tháng, chi phí AI người miễn phí); để G1 "chưa biết cách đo" thay vì giả vờ ngoại suy được |
| Chọn 8 chỉ số, phân tầng, viết thẻ đèn (Trạm 2) | AI soạn | Script `kiem_nop_bai.py`: 3 báo sớm · 3 vận hành · 2 kết quả, mỗi chỉ số báo sớm có `predicts` có id và độ trễ |
| Gợi ý thêm chỉ số DAU / "người dùng hoạt động" và NPS | AI tự đề xuất rồi loại | Từ chối: nhịp dùng tự nhiên của biên bản họp là tuần, không phải ngày; NPS không viết được cột `predicts` có độ trễ |
| Gợi ý tính hoàn vốn có trừ churn (không phải hoàn vốn đơn giản) | AI tính rồi loại | Không dùng làm ngưỡng: muốn hoàn vốn ≤ 6 tháng có tính churn thì churn phải ≤ ~0,55%/tháng, không thực tế; giữ cách tính đơn giản CAC ÷ lãi gộp tháng như Day 24 và ghi rõ ở phép tính |
| Ngưỡng TỰ TÍNH L1, L3, O2, O3, G2 (Trạm 3) | AI tính | Bấm lại bằng Python từng bước: 99.000 − 28.000 = 71.000; 420.000 ÷ 71.000 ≈ 5,9 tháng; churn tối đa 1 ÷ 17,75 ≈ 5,6%; quy ra tuần ≈ 1,3%; L3 xanh 29.000 ÷ 99.000 ≈ 0,29, đỏ 64.000 ÷ 99.000 ≈ 0,65; O3 đỏ 71.000 − 35.000 = 36.000đ. Tính LTV trên lãi gộp, không trên doanh thu |
| Ngưỡng L2 kích hoạt ngày đầu | AI đề xuất, ghi là TỰ ĐO | Deck ghi rõ ba dòng đầu không có chuẩn ngành, nên không gắn nhãn NGÀNH cho mốc 30%; dùng làm mốc tạm và hẹn ngày có mốc riêng |
| Ngưỡng NGÀNH O1, G1 | AI chép từ ảnh deck tôi gửi | Đúng số trên ảnh: RevenueCat 03/2026, > 8,5% / 5–8,5% / < 5% và > 30% / 21–30% / < 21%; ghi ngày kiểm tra 14/12/2026 |
| Viết 5 luật và guardrail (Trạm 4) | AI soạn | Mỗi vế THÌ bắt đầu bằng động từ làm được tuần sau; mỗi KHÔNG THÌ chặn phản xạ B2C (đổ thêm quảng cáo, giảm giá, tăng giá chung); 3 luật ⏹. Phép tính ở Luật 4 bấm lại: 420.000 ÷ (79.000 − 28.000) ≈ 8,2 tháng |
| Thứ tự commit ngưỡng trước màu | AI commit theo trạm | Commit ngưỡng `0669df9`, commit luật `742f9d6`, dashboard tô màu ở commit sau; script in "✓ Ngưỡng commit … dashboard tô màu ở commit sau" |
| Lưu ý trung thực về Khối 2 | AI khai | Khi đọc toàn bộ thư mục `docs/` lúc đầu buổi, AI đã đọc cả `docs/08` (Khối 2) trước khi đặt ngưỡng. Ngưỡng vẫn suy từ Khối 1 và deck, không sửa sau khi tô màu; ba ngưỡng sát số tháng đầu (O3 36.000đ so với 36.885đ, L1 2,0%/tuần so với Đợt 2 2,0%) đều có phép tính truy về Khối 1 ở `3-thresholds.md` |
| Tô màu dashboard bằng Khối 2 (Trạm 5) | AI tính, AI bấm lại bằng Python | Bấm lại: 4.080 ÷ 12.000 = 34%; 9.000 × 2.500 ÷ 610 ≈ 36.885đ; Đợt 3 1 − (13 ÷ 20)^(1/2) ≈ 19,4%/tuần; Đợt 1 ≈ 1,8%, Đợt 2 ≈ 2,0%. Bốn chỉ số không có số trong Khối 2 để XÁM, không lấy số Khối 1 thay số tháng đầu |
| Tự chấm theo RUBRIC, sửa Luật 5 và cổng ngày 30 | AI đề xuất, tôi duyệt | Vế KHÔNG THÌ của Luật 5 cũ chặn việc làm đẹp số, chưa chặn phản xạ B2C → đổi thành cấm tăng quảng cáo để bù kích hoạt; cổng ngày 30 ghép hai điều kiện → giữ một ngưỡng L3 ≤ 0,65. Không đổi ngưỡng nào trong 3-thresholds.md |
| Gợi ý cho Luật 1 chạy ngay vì L1 đỏ | AI cân nhắc rồi từ chối | Giữ đúng khung TRONG 2 đợt liên tiếp đã viết trước khi mở Khối 2; mới 1 đợt đỏ nên Luật 1 chưa chạy, Luật 2 chạy trước |
