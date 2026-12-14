# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Lê Đăng Khoa
Mã sinh viên: 2A202603847

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Tính per call, B rẻ hơn A 20 lần ($0.0100 / $0.0005). Tính per resolved ticket, B đắt hơn A khoảng 3.93 lần ($0.6486 / $0.1652). Phần lớn chi phí của B là tiền người xử lý: $45 trên $45.40, tức 99.1%, của A là 78.9%
2. Cost per resolved của A: (3.20 + 8h) / 92; B: (0.40 + 30h) / 70. Cho A = B: 70 × (3.20 + 8h) = 92 × (0.40 + 30h), suy ra 224 + 560h = 36.8 + 2760h, nên h (tiền chuyển cho người của mỗi ticket) = 187.2 / 2200 ≈ $0.085. Chạy lại `build_scenario` với h = 0.08509: cả hai đều ra $0.0422/resolved ticket. Chỉ khi tiền chuyển cho người dưới khoảng 8.5 cent/ticket thì Haiku mới rẻ hơn và mức đó thấp hơn nhiều so với chi phí thật của một nhân viên hỗ trợ.
3. "Requests served" và "per token" chỉ nhìn thấy dòng Cost/call, nên B có vẻ rẻ hơn 20 lần. Hai thước đo này bỏ qua tỉ lệ giải quyết (70% so với 92%), số lần gọi thêm (4 so với 3), và chi phí chuyển cho người. Đó là những khoản phát sinh ngoài hoá đơn LLM.

## Bài 2 · Visibility & attribution

1. 
2. 
3. 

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
