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

1. Với gate 90%, ngưỡng được chọn là **0.6**: escalate 17.4% ticket lên Sonnet, resolution 90.5%, chi phí $0.00199/resolved. Gọi thẳng Sonnet tốn $0.00819/resolved (resolution 98.3%), nên ngưỡng 0.6 tiết kiệm **75.6%** cost per resolved ticket. Ngưỡng 0.5 rẻ hơn ($0.00145) nhưng chỉ đạt 87.4%, trượt gate.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu nhảy từ 0.6 lên **1.0**, tức là escalate toàn bộ ticket. Chi phí: ngưỡng 0.6 thành $0.15945/resolved, còn ngưỡng 1.0 là $0.03454/resolved. Lý do: mỗi ticket Haiku làm sai giờ tốn $1.5 cho người xử lý, đắt gấp khoảng 180 lần một lần gọi Sonnet (~$0.008). Tiết kiệm tiền model bằng Haiku không bù được tiền người, nên ngưỡng càng cao càng rẻ. Thậm chí ngưỡng 1.0 vẫn đắt hơn gọi thẳng Sonnet ($0.03413) 1.2%, nên lựa chọn tốt nhất là bỏ cascade và gọi thẳng Sonnet.
3. Với `human_cost_usd=0`, chỉ ngưỡng **1.0** đắt hơn gọi thẳng Sonnet: $0.00860 so với $0.00819/resolved (đắt hơn ~5%). Ở ngưỡng 1.0, 100% ticket bị escalate. Mỗi ticket trả cả hai lần gọi (Haiku + Sonnet), nhưng resolution vẫn là 98.3% như Sonnet, vì câu trả lời cuối cùng đều do Sonnet đưa ra. Phần tiền Haiku là trả thêm mà không được gì. Haiku rẻ bằng 1/20 Sonnet, nên cascade chỉ đắt hơn khi tỉ lệ escalate vượt khoảng 95%. Ở ngưỡng 0.9 (escalate 70.7%) vẫn còn rẻ hơn. Với `human_cost_usd=1.5` thì mọi ngưỡng đều đắt hơn gọi thẳng Sonnet (xem câu 2).
4. Cần kiểm thêm:
   - Chạy lại trên ticket thật lấy từ production, có người gán nhãn đúng/sai.
   - Kiểm tra confidence của Haiku có đáng tin không (calibration): ticket Haiku tự chấm 0.9 có thật sự đúng khoảng 90% không.
   - Tính khoảng tin cậy, vì 90.5% chỉ cao hơn gate 0.5 điểm trên 1,000 ticket.
   - Xem resolution theo từng tenant và feature, để chắc không nhóm nào bị kém đi.
   - Đo độ trễ của các ticket bị gọi hai lần.
   - Dùng chi phí người xử lý thật, vì như câu 2 cho thấy, con số này làm đổi hẳn ngưỡng.
   - Triển khai dần (shadow hoặc canary) và theo dõi resolution, có kế hoạch quay lại 100% Sonnet nếu tụt dưới gate.

## Bài 4 · Prompt caching

1. Công thức hoà vốn: h = (w − 1) / (w − r), trong đó w là hệ số ghi cache, r là hệ số đọc (Sonnet r = 0.05).
   - TTL 5 phút (w = 1.25): h = 0.25 / 1.20 ≈ **20.8%**.
   - TTL 1 giờ (w = 2.0): h = 1 / 1.95 ≈ **51.3%**.

   Trả thêm cho TTL 1 giờ khi traffic thưa: hai request cùng prefix thường cách nhau hơn 5 phút, nên cache 5 phút hết hạn trước khi được đọc lại và hit rate thực tế thấp. Đổi sang 1 giờ chỉ có lời khi hit rate với TTL 1 giờ vượt 51.3% và đủ cao để bù phần ghi đắt hơn. Ví dụ ở hit 80%: TTL 1 giờ tốn $0.01244/req, TTL 5 phút tốn $0.01004/req. Với 100k request/ngày (khoảng 70 request/phút), cache 5 phút luôn được dùng lại, nên không cần TTL 1 giờ.
2. Cache chỉ khớp phần prefix giống hệt nhau từ đầu prompt đến breakpoint. Khi đặt order ID lên đầu, mỗi đơn hàng mới tạo ra một prefix khác, nên khoá cache khác. Dù system, policy, tools phía sau giống hệt nhau, chúng vẫn không được dùng lại (`shared_prefix_tokens` = 0). Kết quả là 2 hit / 8 miss, so với 9 hit / 1 miss khi để prefix ổn định trước; 2 hit đó chỉ là vì đơn A1 và B2 bị hỏi lại. Mỗi lần miss vẫn phải **ghi** hơn 8,000 token vào cache với giá ×1.25, tức là trả đắt hơn 25% so với không cache mà gần như không bao giờ được đọc lại.
3. Trước khi cache, output chiếm khoảng 23% cost của request ($0.005 / $0.0214). Sau khi cache với hit 80%, output vẫn là $0.005 nhưng tổng chỉ còn $0.01004, nên chiếm **khoảng 50%** cost. Cache chỉ giảm tiền input, không giảm tiền output. Đòn bẩy tiếp theo là giảm output:
   - Yêu cầu câu trả lời ngắn gọn và đặt `max_tokens`.
   - Dùng output có cấu trúc thay vì văn dài.
   - Chuyển ticket dễ sang model rẻ hơn (cascade như bài 3).
   - Dùng batch (giảm 50%) cho việc không cần trả lời ngay.
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85, cache có 8 hit, trong đó 7 hit sai đáp án. False-hit rate là **88%**, nên cứ 8 lần dùng cache thì 7 lần trả sai. Các cặp sai chỉ khác mã đơn, số điện thoại hoặc mã giảm giá, ví dụ #48213 và #48291. Hậu quả cho khách:
   - Nhận trạng thái giao hàng, phí ship hoặc tình trạng hoàn tiền của đơn người khác.
   - Được báo mã SALE20 còn dùng được trong khi thực ra không.
   - Bị lộ thông tin đơn của người khác: sai thông tin, mất niềm tin, và có thể là sự cố bảo mật dữ liệu.

   Hệ thống cũng không biết mình trả lời sai, vì false hit trông giống hệt một lần cache hit bình thường.
2. Ở ngưỡng 0.95, số hit về 0: false hit hết, nhưng cả 8 cặp paraphrase cũng không còn được dùng cache. Cache trở nên vô dụng, chỉ tốn tiền embedding. Vấn đề gốc là similarity không tách được hai nhóm: cặp near-miss cao nhất (SALE50/SALE20) được 0.930, còn cao hơn mọi cặp paraphrase (cao nhất 0.924). Vì vậy không có ngưỡng nào vừa giữ paraphrase vừa chặn near-miss. Khác nhau một chữ số chỉ làm đổi vài trigram, nên điểm vẫn rất cao. Cần thêm một bước kiểm tra khác ngoài similarity, như entity guard.
3. Entity guard chỉ so các từ có chữ số, nên bỏ sót những khác biệt không có số:
   - Phủ định: "Có giao chủ nhật không?" so với "Không giao chủ nhật à?".
   - Ngày tháng viết bằng chữ: "hôm nay" / "ngày mai", "thứ hai" / "thứ ba".
   - Số viết bằng chữ: "thiếu hai món" / "thiếu ba món".
   - Tên sản phẩm hoặc địa điểm: "áo đỏ" / "áo xanh", "nội thành" / "ngoại thành".
   - Câu hỏi phụ thuộc người hỏi nhưng không có mã: "Đơn của tôi đang ở đâu?" từ hai khách khác nhau có cùng entity (rỗng). Guard cho qua, và khách sau nhận được đơn của khách trước.

   Ngược lại, cùng một số viết khác cách ("0903 123 456" và "0903123456") sẽ bị guard chặn nhầm. Vì vậy, các câu hỏi phụ thuộc từng khách nên chia cache theo user, hoặc không dùng semantic cache.
4. (tuỳ chọn; chưa đo vì không có API key, đây là lập luận) Bẫy **nặng thêm**. Embedding thật hiểu nghĩa câu, nên paraphrase được điểm cao hơn. Nhưng nó cũng coi "#48213" và "#48291" gần như giống nhau, vì mã số ít mang nghĩa. Vì vậy near-miss cũng lên điểm rất cao, có thể vượt 0.95. Ở ngưỡng 0.85, hit rate tăng nhưng số false hit cũng tăng, và tăng ngưỡng vẫn không tách được hai nhóm. Entity guard vẫn bắt buộc phải có.

## Bài 6 · Log sampling

1. Đo được **giảm 5.9 lần**: từ 50,000 log còn 8,538, giữ đủ 98/98 log ERROR. Với 1M log/ngày, cost giảm từ $2.10 còn $0.36/ngày. Mức giảm thấp hơn "10–100×" vì tập giả lập có nhiều trace phải giữ nguyên: 567/5,000 trace (11.3%) có WARN, ERROR, chậm hơn 10s hoặc đắt hơn $1. Các trace này đóng góp 5,670 log, chiếm 66% số log giữ lại. Nếu chỉ tính trace bình thường thì mức giảm là 15.5 lần (44,330 → 2,868), nằm trong khoảng của slide. Hệ thống thật có ít trace lỗi hoặc chậm hơn, nên sẽ giảm được nhiều hơn.
2. Dùng chung `bucket(trace_id)` để một trace được giữ hoặc bỏ **cả cụm**, không bị cắt vụn.
   - Nếu tung đồng xu riêng cho từng log, mỗi trace sẽ còn lại vài bước lẻ (ví dụ giữ bước 3, mất bước 4). Khi đó không đọc lại được agent đã làm gì trong vòng lặp, nên không debug được.
   - Với bucket chung, trace có bucket < 1% được giữ cả INFO lẫn DEBUG, tức là có trace đầy đủ.
   - Bucket là hàm băm cố định theo trace_id, nên mọi service tự ra cùng một quyết định mà không cần trao đổi với nhau.
3. Head sampling quyết định giữ hay bỏ ngay khi request bắt đầu, lúc chưa biết request sẽ chậm, đắt hay lỗi. Nó chỉ giữ ngẫu nhiên khoảng 10% số trace, nên sẽ bỏ khoảng 90% trong 176 trace chậm và 45 trace đắt hơn $1. Đó lại là những trace quan trọng nhất, ví dụ agent bị lặp vô hạn hoặc gọi tool quá nhiều. Tail sampling giữ log trong bộ đệm đến khi trace kết thúc, xem latency và cost thực tế rồi mới quyết định.
4. Một số cách chỉnh policy:
   - Tăng tỉ lệ giữ **trọn trace** cho request bình thường (ví dụ bucket < 2–5%, đủ mọi level), nhưng chỉ cho feature hoặc tenant đang cần debug và trong thời gian giới hạn, rồi trả về 1%.
   - Chia mẫu theo feature/tenant, để feature ít traffic cũng có đủ mẫu.
   - Thay log thô bằng metric tổng hợp: số bước, số tool call, token, histogram latency cho 100% request. Metric rẻ hơn log rất nhiều.
   - Phí index ($1.70/1M event) đắt hơn phí ingest (4 GB × $0.10 = $0.40 cho 1M log 4 KB). Vì vậy có thể đưa log bình thường vào kho lưu trữ rẻ không index, khi cần mới lấy ra (rehydrate).
   - Đặt hạn mức ngân sách log mỗi ngày và tự hạ tỉ lệ sampling khi gần chạm hạn mức.

## Bài 7 · Cut-validation gate

1. Rẻ nhất là **100% Haiku 5.5**: $0.00049/resolved, rẻ hơn baseline 94%. Nhưng nó bị loại vì chất lượng tụt: eval score chỉ còn 0.818. Con số này dưới mức tối thiểu 0.90 (`eval_below_min`), và giảm 0.102 so với baseline 0.920, vượt mức cho phép 0.02 (`eval_regression`). Rẻ mà trả lời sai thì ticket phải chuyển cho người, giống kết luận ở bài 1 và bài 3. Ứng viên duy nhất PASS là cascade ngưỡng 0.6: rẻ hơn 76%, eval 0.905, đủ cả 5 kiểm tra.
2. Scale-to-zero FAIL vì cold start: 2/20 request (10%) có TTFT 8,900–9,300 ms. Vì vậy p95 TTFT là 8,900 ms, vượt SLO 800 ms, và p95 latency cũng vượt. 18 request còn lại đều dưới 520 ms. Đề xuất: ban đêm **không tắt hẳn, giữ 1 replica nhỏ luôn chạy** (min replicas = 1) thay vì về 0. Có thể thêm hai cách:
   - Bật lại máy theo lịch trước giờ traffic tăng buổi sáng.
   - Khi máy đang khởi động thì chuyển request sang API (Sonnet), để khách không phải chờ.

   Chỉ cần tỉ lệ request gặp cold start dưới 5% thì p95 TTFT về khoảng 520 ms, qua SLO. Một replica nhỏ ban đêm tốn ít, nên vẫn giữ được phần lớn khoản tiết kiệm 17%.
3. Mục đích của một lần "cắt cost" là giảm cost. Nếu cost không giảm mà vẫn ship thì ta chịu rủi ro thay đổi hệ thống mà không được gì. Ứng viên order ID lên đầu còn **tăng** cost 11% ($0.0091 so với $0.00819), vì cache gần như không bao giờ hit nhưng mỗi lần miss vẫn trả write premium (bài 4). Chất lượng và latency không đổi nên các kiểm tra khác đều qua. Nếu gate chỉ kiểm chất lượng, thay đổi làm tốn tiền hơn này sẽ lọt lên production mà không ai biết. Vì vậy gate dùng `>=`: cost bằng baseline cũng tính là không tiết kiệm.
4. Gắn script vào **CI/CD như một bước bắt buộc**, chạy trước khi merge hoặc deploy bất kỳ thay đổi nào ảnh hưởng đến cost: đổi model, ngưỡng router hoặc cascade, cấu trúc prompt và cache, cấu hình hạ tầng (scale-to-zero). Đặc biệt phải chạy **trước khi đổi cấu hình router ở production**, vì loại thay đổi này thường không qua code review. Exit code 1 sẽ chặn deploy. Sau khi ship, chạy lại định kỳ trên traffic thật để phát hiện chất lượng tụt dần. Quyền override: không để người đề xuất tự override. Chỉ người chịu trách nhiệm chất lượng sản phẩm (product/eng owner) cùng người phụ trách FinOps được duyệt, phải ghi lý do và thời hạn vào log. Không được override luật chất lượng (eval) chỉ để tiết kiệm tiền.
