# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Đọc repo Day 24 và đối chiếu số ChấmNhanh (chi phí 1.619đ, biên, LTV/CAC, NPV) | AI đọc và tính lại; bạn quyết định dùng số nào | Tự đối chiếu với cell cached của file Excel. Phát hiện biên sau chia 55% ở sheet 2 là sai, đúng là 68,9%; bạn chưa quyết định sửa Day 24 |
| Chọn loại mô hình (Trạm 1) | AI đặt câu hỏi và đề xuất B2B; bạn trả lời từng câu | Bạn tự chọn đáp án ở từng vòng; câu chốt "B2B" do bạn xác nhận. Gợi ý B2B2C bị bỏ vì học viên không nhận kết quả trực tiếp |
| Chọn 7 chỉ số, đèn bật trước, predicts (Trạm 2) | AI đề xuất, bạn chọn | Bạn chọn từng phương án. Từ chối chỉ số "tiền AI ÷ doanh thu" của slide B2C vì slide B2B không có chỉ số chi phí AI; thay bằng tiền AI ÷ doanh thu tự tính |
| Đổi đèn bật trước từ "tỷ lệ ghế dùng" sang "ngày đến kết quả" | AI đề xuất dựa trên slide (dòng ★) | Đối chiếu với slide B2B trong ảnh bạn gửi. Đây là giả định của AI: ký hiệu ★ không ghi rõ là đèn bật trước |
| Đặt ngưỡng V3 và K1 (Trạm 3) | AI tính, bạn chọn phương án | Tự tính lại: 769 ÷ 5.210 ≈ 14,8%; 850 ÷ 5.210 ≈ 16,3%; 40% × 5.210 − 850 = 1.234đ; LTV = 3.590.602 × 22,2 ≈ 79,8 triệu; 79,8 ÷ 7 ≈ 11,4 lần |
| Viết luật, cổng, kill criteria (Trạm 4–5) | AI soạn nháp, bạn duyệt | Kiểm tra ngày: 14/12/2026 + 30 = 13/01/2027; + 60 = 12/02/2027; + 90 = 14/03/2027. Số giả định Khối 2 (40 ngày, 45%, 55%) do AI đề xuất và được ghi là giả định |
| Điền các file và checker | AI soạn, chạy kiem_nop_bai.py | Chạy checker sau mỗi lần sửa; sửa các cảnh báo về vế KHÔNG THÌ và predicts |
| Ghi ngưỡng vào 3-thresholds.md và commit trên nhánh tram-3-nguong | AI soạn, bạn duyệt | Bạn duyệt commit; AI không push. Nhánh riêng vì quy tắc không commit lên main |
