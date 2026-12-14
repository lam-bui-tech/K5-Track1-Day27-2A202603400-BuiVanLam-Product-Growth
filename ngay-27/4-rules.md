# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · S1 ⏹
- NẾU: S1 (ngày từ ký đến kết quả đo được) > 60 ngày
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 3 khách ký mới trong 2 tuần đó
- THÌ: dừng ký khách mới; gọi 3 khách chậm nhất để đặt lịch duyệt bài trong tuần tới
- KHÔNG THÌ: không giảm giá để kéo khách vào

## Luật 2 · V1 ⏹
- NẾU: V1 (% khách chạy thử rồi ký thật) < 35%
- TRONG: 1 quý
- VÀ: ≥ 10 khách đã chạy thử trong quý
- THÌ: dừng mở chạy thử mới; đổi gói chạy thử thành 30 ngày có hỗ trợ, bắt đầu từ sáng thứ Hai tới
- KHÔNG THÌ: không hạ giá gói năm để bù

## Luật 3 · V2
- NẾU: V2 (% tài khoản được cấp thật sự dùng) < 30%
- TRONG: 2 tuần
- VÀ: ≥ 20 tài khoản được cấp
- THÌ: gọi 5 tài khoản không dùng để hỏi lý do; thu hồi tài khoản cấp dư
- KHÔNG THÌ: không cấp thêm tài khoản cho trung tâm đang thấp

## Luật 4 · V3 ⏹
- NẾU: V3 (tiền AI ÷ doanh thu sau chia) > 24%
- TRONG: 2 tháng liên tiếp
- THÌ: đóng băng đổi sang model lớn hơn; chuyển việc đơn giản sang model rẻ hơn trong 1 tuần
- KHÔNG THÌ: không hạ giá từng bài xuống dưới giá sàn 4.858đ

## Luật 5 · S3
- NẾU: S3 (% hợp đồng chết ở khâu duyệt) > 20%
- TRONG: 1 tháng
- VÀ: ≥ 5 hợp đồng đến khâu duyệt
- THÌ: gọi phòng mua hàng lấy 3 lý do chết hàng đầu; sửa tài liệu duyệt trong 2 tuần
- KHÔNG THÌ: không bỏ qua bước duyệt để kịp hợp đồng

## Guardrail

- Khi đẩy V1 lên bằng cách giảm giá, V3 không được vượt 24%; vượt thì thay đổi đó không tính là thắng.
- Khi đẩy S2 (cơ hội ÷ chỉ tiêu) lên, S1 không được đỏ (> 60 ngày); đỏ thì dừng tăng S2.
