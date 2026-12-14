# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Lê Đăng Khoa
Mã sinh viên: 2A202603847

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Tính per call, B rẻ hơn A 20 lần ($0.0100 / $0.0005). Tính per resolved ticket, B đắt hơn A khoảng 3.93 lần ($0.6486 / $0.1652). Phần lớn chi phí của B là tiền người xử lý: $45 trên $45.40, tức 99.1%, của A là 78.9%
2. Cost per resolved của A: (3.20 + 8h) / 92; B: (0.40 + 30h) / 70. Cho A = B: 70 × (3.20 + 8h) = 92 × (0.40 + 30h), suy ra 224 + 560h = 36.8 + 2760h, nên h (tiền chuyển cho người của mỗi ticket) = 187.2 / 2200 ≈ $0.085. Chạy lại `build_scenario` với h = 0.08509: cả hai đều ra $0.0422/resolved ticket. Chỉ khi tiền chuyển cho người dưới khoảng 8.5 cent/ticket thì Haiku mới rẻ hơn và mức đó thấp hơn nhiều so với chi phí thật của một nhân viên hỗ trợ.
3. "Requests served" và "per token" chỉ nhìn thấy dòng Cost/call, nên B có vẻ rẻ hơn 20 lần. Hai thước đo này bỏ qua tỉ lệ giải quyết (70% so với 92%), số lần gọi thêm (4 so với 3), và chi phí chuyển cho người. Đó là những khoản phát sinh ngoài hoá đơn LLM.

## Bài 2 · Visibility & attribution

1. Theo report, acme tốn nhất: $0.1320 (40.8% spend prod). Nhưng acme chỉ hơn lawfirm $0.016, còn nhóm (untagged) có $0.027 (req-012, không có tag tenant và team_id là null). Nếu req-012 thuộc lawfirm thì lawfirm thành $0.143 và vượt acme. Vì vậy tôi sẽ trả lời CFO: "acme đang tốn nhất, nhưng chưa chắc chắn vì còn 8.3% spend chưa biết thuộc tenant nào". Ngoài ra report chỉ tính prod; nếu tính cả dev/staging thì tổng là $0.4808 và tenant nội bộ internal tốn nhất ($0.15).
2. Luật đề xuất: ở prod, gateway tự điền tag còn thiếu nếu suy ra được từ API key (tenant từ team_id, feature mặc định của key). Như vậy req-008 thiếu feature sẽ được điền. Riêng user_id thì gateway không suy ra được, vì một key dùng chung cho nhiều người dùng; request thiếu user_id (như req-007) vẫn được cho chạy nhưng gắn user_id=unknown và gửi cảnh báo cho đội phụ trách để sửa code. Ở dev/staging thì chặn hẳn request thiếu tag, để lỗi bị phát hiện trước khi lên prod. Cách này không chặn nhầm request thật của khách ở prod, mà vẫn ép đội dev gắn đủ tag.
3. __Showback__. Lý do: dữ liệu chưa đủ sạch để tính tiền thật, vì còn 8.3% spend prod chưa biết thuộc tenant nào và 5.8% spend thiếu tag bắt buộc. Nếu chargeback ngay thì phần tiền này không biết thu của ai, và tính sai sẽ khiến tenant khiếu nại. Rủi ro của showback: tenant chỉ nhận báo cáo, không bị trừ tiền thật, nên có thể không thay đổi cách dùng và chi phí vẫn tăng. Khi tỉ lệ untagged về gần 0 trong vài tháng liên tiếp thì chuyển sang chargeback.

## Bài 3 · Routing & cascade theo Pareto

1. 
2. 
3. 
4. 

## Bài 4 · Prompt caching

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
