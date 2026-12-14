# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 (tốc độ rơi từ W4) > 2,0%/tuần
- TRONG: 2 đợt đăng ký liên tiếp
- VÀ: mỗi đợt ≥ 1.000 người đăng ký (dưới mức này 1 điểm % là nhiễu)
- THÌ: Đóng băng ngân sách quảng cáo ở mức tháng trước và cắt chiến dịch / kênh đã đem về hai đợt đó; chuyển 1 PM + 1 kỹ sư sang sửa trải nghiệm tuần 2–4 (nhắc trước cuộc họp đã có trong lịch, gửi biên bản qua email) trong 2 tuần.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo để bù số đăng ký mới; đổ thêm người vào một cái xô thủng chỉ làm CAC thật tăng.

## Luật 2 · O3 ⏹
- NẾU: O3 (chi phí AI người miễn phí gánh trên mỗi người trả tiền) > 36.000đ
- TRONG: 1 tháng chốt sổ (số chi phí không nhiễu như số hành vi, và chờ thêm một tháng là đốt thêm một tháng tiền)
- VÀ: số người trả tiền cuối tháng ≥ 300
- THÌ: Giới hạn gói miễn phí còn 3 cuộc họp × tối đa 30 phút mỗi cuộc và chuyển người miễn phí sang mô hình rẻ hơn; dừng ghi tự động cho tài khoản miễn phí không mở app 14 ngày.
- KHÔNG THÌ: Không chạy thêm quảng cáo để "pha loãng" chi phí miễn phí bằng thêm người trả tiền (mỗi người trả tiền từ quảng cáo kéo theo cả chục người miễn phí); không xoá hẳn gói miễn phí khi chưa đo tác động lên O1.

## Luật 3 · L3 ⏹
- NẾU: L3 (chi phí AI nhóm 10% dùng nặng ÷ 99.000đ) > 0,65
- TRONG: 2 tuần liên tiếp (cộng dồn 30 ngày)
- VÀ: nhóm 10% có ≥ 50 người
- THÌ: Giới hạn gói 99.000đ ở 20 giờ ghi/tháng (dùng hợp lý), tách gói "Pro" cho người cần ghi nhiều hơn; dừng chạy lại tóm tắt toàn bộ bản ghi dài bằng mô hình lớn, chỉ tóm tắt phần mới.
- KHÔNG THÌ: Không tăng giá chung cho mọi người trả tiền (90% người đang có lãi gộp tốt sẽ chịu thay cho 10%); không khoá tài khoản người dùng nặng.

## Luật 4 · O1
- NẾU: O1 (dùng thử → trả tiền trong 30 ngày) < 5%
- TRONG: 2 đợt đăng ký tháng liên tiếp
- VÀ: mỗi đợt ≥ 2.000 đăng ký
- THÌ: Đặt màn hình mời trả tiền ngay lúc người dùng chạm hạn mức 3 cuộc họp, kèm biên bản thứ 4 bị làm mờ; gọi cho 15 người đã chạm hạn mức mà không trả tiền để hỏi vì sao, trong tuần đó.
- KHÔNG THÌ: Không giảm giá gói tháng dưới 99.000đ: ở 79.000đ lãi gộp còn 51.000đ, hoàn vốn 420.000 ÷ 51.000 ≈ 8,2 tháng, trượt mục tiêu 6 tháng.

## Luật 5 · L2
- NẾU: L2 (kích hoạt ngày đầu) < 27%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần ≥ 1.000 đăng ký
- THÌ: Đổi bước 1 của onboarding thành "kết nối lịch → chọn cuộc họp kế tiếp để Keeply ghi", và gửi nhắc 10 phút trước cuộc họp đó; cắt các màn giới thiệu tính năng trước bước này.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo để bù số người kích hoạt bằng thêm đăng ký: người mới không kích hoạt ngày đầu thì quảng cáo thêm chỉ đổ thêm người miễn phí không trả tiền và đẩy O3 lên.

## Guardrail

- Khi siết gói miễn phí (Luật 2) hoặc đẩy màn hình trả tiền sớm hơn (Luật 4): O1 không được xuống dưới 5% và L2 không được xuống dưới 27% trong 2 tuần sau thay đổi; vượt thì thay đổi đó không tính là thắng và quay lại bản cũ.
- Khi giới hạn giờ ghi của nhóm dùng nặng (Luật 3): O2 không được vượt 5,6%/tháng; người dùng nặng là người trả tiền trung thành nhất, cắt chi phí mà đẩy họ đi là đổi lãi gộp lấy churn.
