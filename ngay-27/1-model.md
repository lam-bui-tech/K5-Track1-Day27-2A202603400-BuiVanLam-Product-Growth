# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Trung tâm ngoại ngữ trả phí cố định 3,9 triệu/tháng cho 600 bài, vượt thì 5.500đ/bài. Đối tác phân phối giữ 20% doanh thu nhưng không phải người mua.
- Ai dùng: Giáo viên của trung tâm. Họ làm việc trong giao diện ChấmNhanh, chấm và duyệt bài trước khi trả kết quả cho học viên. Đây là nhân viên của cùng trung tâm đã trả tiền.
- Chạm người dùng cuối: Không. Học viên không nhận gì trực tiếp từ ChấmNhanh; giáo viên duyệt bài trước khi gửi kết quả. Đối tác phân phối không tiếp xúc hay giữ dữ liệu bài làm của học viên, nên đối tác chỉ là kênh bán.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ trung tâm ngoại ngữ, người dùng là giáo viên của chính trung tâm đó, và học viên chỉ nhận kết quả đã được giáo viên duyệt, không qua sản phẩm của chúng tôi. Đối tác phân phối chỉ là kênh bán, không chạm người dùng cuối.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được (★) | Chưa đo được, làm được trong 2 tuần | Cần log thời điểm ký và thời điểm giáo viên duyệt bài đầu tiên (xuất từ hệ thống duyệt) |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Chưa đo được, làm được trong 2 tuần | Cần gắn giai đoạn và chỉ tiêu quý cho từng cơ hội trong CRM |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Chưa đo được, làm được trong 2 tuần | Cần gắn lý do dừng cho từng hợp đồng ở khâu duyệt |
| % khách chạy thử rồi ký thật | Chưa đo được, làm được trong 2 tuần | Cần danh sách khách chạy thử và trạng thái ký trong CRM |
| % người được cấp tài khoản thật sự dùng | Chưa đo được, làm được trong 2 tuần | Cần log tài khoản và bài duyệt theo tuần |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Khối 1 của Day 24 (sheet 2, dòng 21): 55% doanh thu đến từ khách dùng nhiều |
