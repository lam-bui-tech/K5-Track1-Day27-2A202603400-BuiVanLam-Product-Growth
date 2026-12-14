# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: ChấmNhanh (trợ lý AI chấm bài viết tiếng Anh cho trung tâm ngoại ngữ)
- Loại: B2B
- Cập nhật: 14/12/2026 · **Số tháng đầu là GIẢ ĐỊNH** (bài D, chưa có dữ liệu thật)
- ĐÈN BẬT TRƯỚC: S1 · Ngày từ ký đến kết quả đo được · hiện 40 ngày (giả định) · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | S1 | Ngày từ ký đến kết quả đo được | 40 ngày (giả định) | < 30 / 30–60 / > 60 ngày | NGÀNH (deck B2B, kiểm tra 14/12/2026) | V1 | VÀNG |
| BÁO SỚM | S2 | Cơ hội ÷ chỉ tiêu quý | chưa đo được | chưa có mốc | TỰ ĐO | V1 | XÁM |
| BÁO SỚM | S3 | % hợp đồng chết ở khâu duyệt | chưa đo được | chưa có mốc | TỰ ĐO | V1 | XÁM |
| VẬN HÀNH | V1 | % khách chạy thử rồi ký thật | 45% (giả định) | > 50 / 35–50 / < 35 % | NGÀNH (ICONIQ 2026, kiểm tra 14/12/2026) | K1 | VÀNG |
| VẬN HÀNH | V2 | % tài khoản được cấp dùng thật | 55% (giả định) | > 60 / 30–60 / < 30 % | TỰ ĐO | V1 | VÀNG |
| VẬN HÀNH | V3 | Tiền AI ÷ doanh thu sau chia | 14,8% (769đ ÷ 5.210đ, từ Day 24) | < 15 / 15–24 / > 24 % | TỰ TÍNH (V3) | K1 | XANH |
| KẾT QUẢ | K1 | LTV/CAC và thời gian hoàn vốn | chưa đo được | xanh: ≥ 3 lần và < 12 tháng | TỰ TÍNH (K1) | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ **Luật 1 (S1):** NẾU S1 > 60 ngày, TRONG 2 tuần liên tiếp, VÀ ≥ 3 khách ký mới, THÌ dừng ký khách mới và gọi 3 khách chậm, KHÔNG THÌ không giảm giá để kéo khách.
2. ⏹ **Luật 2 (V1):** NẾU V1 < 35%, TRONG 1 quý, VÀ ≥ 10 khách chạy thử, THÌ dừng mở chạy thử mới và đổi gói chạy thử thành 30 ngày có hỗ trợ, KHÔNG THÌ không hạ giá gói năm để bù.
3. **Luật 3 (V2):** NẾU V2 < 30%, TRONG 2 tuần, VÀ ≥ 20 tài khoản, THÌ gọi 5 tài khoản không dùng và thu hồi tài khoản cấp dư, KHÔNG THÌ không cấp thêm tài khoản cho trung tâm đang thấp.
4. ⏹ **Luật 4 (V3):** NẾU V3 > 24%, TRONG 2 tháng liên tiếp, THÌ đóng băng đổi sang model lớn và chuyển việc đơn giản sang model rẻ trong 1 tuần, KHÔNG THÌ không hạ giá từng bài dưới 4.858đ.
5. **Luật 5 (S3):** NẾU S3 > 20%, TRONG 1 tháng, VÀ ≥ 5 hợp đồng đến khâu duyệt, THÌ gọi phòng mua hàng lấy 3 lý do chết hàng đầu và sửa tài liệu duyệt trong 2 tuần, KHÔNG THÌ không bỏ qua bước duyệt để kịp hợp đồng.

- GUARDRAIL: khi đẩy V1 lên bằng giảm giá, V3 không được vượt 24%; khi đẩy S2 lên, S1 không được đỏ (> 60 ngày).
- LUẬT CHẠY ĐẦU TIÊN: chưa có luật nào chạy với số giả định. Gần nhất là Luật 2: V1 = 45%, còn cách ngưỡng đỏ 35% là 10 điểm; Luật 1: S1 = 40 ngày, còn cách 60 ngày là 20 ngày.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề. Ngày tính từ 14/12/2026.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | S1 | ≥ 3 khách có mốc S1 đo được | Log duyệt bài xuất từ hệ thống | FIX một lần: sửa cách ghi log để đo đủ |
| Ngày 60 (12/02/2027) | V1 | ≥ 35% trên ≥ 10 khách chạy thử | Bảng CRM khách chạy thử | PIVOT: đổi gói chạy thử |
| Ngày 90 (14/03/2027) | V3 | ≤ 24% trung bình 2 tháng gần nhất | Báo cáo tiền AI theo tháng | KILL mở rộng nếu V3 > 24% hai tháng liên tiếp |

- KILL CRITERIA: đến 14/03/2027, nếu V1 < 35% hai tháng liên tiếp thì dừng mở rộng chạy thử.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| S2 · Cơ hội ÷ chỉ tiêu quý | Gắn giai đoạn và chỉ tiêu quý cho từng cơ hội trong CRM | 30/06/2027 |
| S3 · % hợp đồng chết ở khâu duyệt | Gắn lý do dừng cho từng hợp đồng ở khâu duyệt | 08/02/2027 |
| V2 · % tài khoản được cấp dùng thật | Log tài khoản và bài duyệt theo tuần | 08/02/2027 |
| K1 · LTV/CAC và thời gian hoàn vốn | Ba tháng doanh thu, chi phí AI và CAC đã ghi nhận | 14/03/2027 |
