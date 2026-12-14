# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| S1 | Ngày từ ký đến kết quả đo được | < 30 ngày | 30–60 ngày | > 60 ngày | NGÀNH: deck Day 27, slide B2B · kiểm tra 14/12/2026 | Đây là mức của bộ chỉ số đề bài, không phải số đo thị trường; dùng để đọc xu hướng, chưa so với ChấmNhanh vì chưa có số thật. |
| S2 | Cơ hội đang có ÷ chỉ tiêu quý | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 quý từ 14/12/2026, dự kiến có mốc ngày 30/06/2027 | Slide ghi "3 lần" là quy ước không có nguồn, và ChấmNhanh chưa có tỷ lệ chốt để tự tính. |
| S3 | % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 08/02/2027 | Không có số ngành đi kèm và repo Day 24 không có dữ liệu phễu. |
| V1 | % khách chạy thử rồi ký thật | > 50% | 35–50% | < 35% | NGÀNH: ICONIQ 2026 · kiểm tra 14/12/2026 | Mốc 50% là tỷ lệ chạy thử → ký thật ngành B2B 2026; đây là số chung cho B2B, không riêng giáo dục. |
| V2 | % người được cấp tài khoản thật sự dùng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 08/02/2027 | Slide không có nguồn cho các mức 60% và 30%, nên chưa đủ căn cứ để đặt ngưỡng. |
| V3 | Tiền AI ÷ doanh thu (sau chia) | < 15% | 15–24% | > 24% | TỰ TÍNH: xem phép tính V3 | Mức 24% là ngưỡng mà biên gộp còn đúng 60% (mục tiêu sheet 4 Day 24), nên chi phí AI vượt đó là đã đẩy biên xuống dưới mục tiêu. |
| K1 | LTV/CAC và thời gian hoàn vốn | Xanh: LTV/CAC ≥ 3 lần và hoàn vốn < 12 tháng | Vàng: một trong hai không đạt | Đỏ: cả hai không đạt | TỰ TÍNH: xem phép tính K1 | Ngưỡng 3 lần và 12 tháng là mục tiêu đã chốt ở Day 24; kịch bản xấu rơi xuống vàng, đúng với đánh giá "cần cải thiện" trong sheet 4. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### V3

- Doanh thu sau chia mỗi bài: 6.512,5đ × (1 − 20%) = 5.210đ (sheet 2, ô D17 và B27 của Day 24).
- Chi phí không phải tiền AI mỗi bài: 600đ (người kiểm tra) + 150đ (đánh giá) + 80đ (hạ tầng) + 20đ (khác) = 850đ → 850 ÷ 5.210 ≈ 16,3%.
- Tổng chi phí tối đa để biên gộp ≥ 60%: 40% × 5.210đ = 2.084đ.
- Tiền AI tối đa: 2.084đ − 850đ = 1.234đ → 1.234 ÷ 5.210 ≈ 23,7%. Đây là mốc đỏ của V3 (làm tròn 24%).
- Hiện tại: 769đ ÷ 5.210đ ≈ 14,8%. Lưu ý: số này sát ngưỡng xanh 15%.

### K1

- Lợi nhuận gộp mỗi khách mỗi tháng (cơ sở): 3.590.602đ (sheet 4, C6).
- Số tháng ở lại: 1 ÷ 4,5% ≈ 22,2 tháng (sheet 4, C8).
- LTV = 3.590.602đ × 22,2 ≈ 79,8 triệu.
- LTV/CAC cơ sở: 79,8 triệu ÷ 7 triệu (CAC, sheet 4, C10) ≈ 11,4 lần → xanh (≥ 3).
- Hoàn vốn cơ sở: 7 triệu ÷ 3.590.602đ ≈ 1,9 tháng → xanh (< 12).
- Kịch bản xấu: LTV/CAC = 30,9 triệu ÷ 10,5 triệu ≈ 2,9 lần (< 3, không đạt); hoàn vốn = 10,5 triệu ÷ 2.224.722đ ≈ 4,7 tháng (đạt) → vàng.
