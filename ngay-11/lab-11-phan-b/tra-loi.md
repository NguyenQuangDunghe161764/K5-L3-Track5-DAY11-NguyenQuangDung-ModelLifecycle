# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Bốn đặc trưng có phân phối như tập kiểm định cố định | Ít nhất một phân phối đầu vào khác tập kiểm định | 0,01 mỗi tháng cho thống kê PSI lớn nhất | Một phía trên của PSI |
| Đặc trưng × tháng | Phân phối đặc trưng bằng nhau giữa tháng và tập kiểm định | Có ít nhất một khoảng khác tỷ lệ | 0,05 cho họ 24 phép, báo thêm kết quả thô | Hai chiều về chênh lệch tỷ lệ, đuôi trên χ² |
| Tỷ lệ duyệt theo thời gian | Xác suất đề xuất duyệt giữ ở mức nền T1–T2 | Xác suất tăng hoặc giảm kéo dài | Không đặt α cố định cho mỗi lần nhìn. CUSUM dùng k = 0,5, h = 5, ARL0 mục tiêu khoảng 465 quan sát mỗi phía | Hai phía |
| DI giới tính tháng t | DI = 0,80 khi đối chiếu KTC theo tháng. Với tính lực, H0: DI ≥ 0,91 | DI ≠ 0,80 khi đối chiếu KTC. Với tính lực, H1: DI < 0,91 | 0,05 | Hai phía cho KTC, một phía dưới cho lực kiểm định |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019, lấy từ 2.000 mẫu bootstrap n = 800.
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6, mỗi tháng p = 0.0005 ở α = 0.01. T1 và T2 có p = 0.1059 và 0.3018.
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Khắt khe khi phát tín hiệu, vì cần PSI cao hơn nhiều so với p99 = 0.019. Ngưỡng 0.10 là ngưỡng vận hành theo độ lớn, còn 0.019 là ngưỡng thống kê ở thiết kế bootstrap này.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp đến 3 chữ số cho từng đặc trưng (0.017, 0.014, 0.017, 0.012). Tập gốc M = 977 cố định, chỉ tháng N = 800 được lấy mẫu lại. Nếu cả hai tập là mẫu ngẫu nhiên thì phương sai có hai thành phần.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: PSI 1.286 ở T4 cho thấy thay đổi đầu vào lớn hơn nhiều so với 0.173 ở T6. p = 0.0005 là sàn mô phỏng của 2.000 lần lấy mẫu và không đo độ lớn hay tác động nghiệp vụ. T6 vẫn nghiêm trọng vì ngưỡng sai phê duyệt.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6/24 / 5/24 / 5/24.
- Ô bị loại sau hiệu chỉnh: T5 × loại xe, p = 3.06e-02. Bonferroni dùng 0.00208. Ở hạng 6, ngưỡng BH là 0.0125 và các hạng sau cũng không đạt.
- Vì sao ô đó nhiều khả năng là báo động sai: Tín hiệu sát mức 5% khi xét riêng, biến mất dưới cả hai hiệu chỉnh và PSI loại xe T5 chỉ 0.02. Nếu mọi H0 đúng thì kỳ vọng 1.2 báo sai trong 24 phép, với xác suất có ít nhất một báo sai khoảng 0.71 dưới giả định độc lập. Vẫn giữ ô này để theo dõi kỳ sau.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406, trước báo động tăng Q02421. Đối chiếu TD-03 đổi bộ đề.
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107, trước báo động giảm Q04116. Đối chiếu ngưỡng 0.58 trong nhật ký quyết định. CUSUM ước lượng điểm bắt đầu bằng dữ liệu có nhiễu, còn nhật ký giúp xác định thời điểm cấu hình thực có hiệu lực.
- Báo động không nối được với thay đổi nào trong nhật ký: Báo giảm T2 tại Q01503, ước lượng bắt đầu Q01494. Chưa có thay đổi đối ứng trong nhật ký và T2 thuộc giai đoạn dùng để ước lượng mức nền.
- Giải thích bằng ARL0: ARL0 xấp xỉ 465 quan sát mỗi phía theo thiết kế chuẩn được nêu trong lab. Với 4.800 quan sát và đặt lại sau mỗi báo, tín hiệu ngẫu nhiên có thể lặp. Đây là mốc tham khảo, ARL0 thực tế của chuỗi nhị phân với p0 ước lượng cần hiệu chuẩn lại bằng mô phỏng.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 [0.91, 1.00], cao hơn 0.80. T6 [0.50, 0.75], thấp hơn 0.80.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362, khoảng 4 tháng nếu có 100 ứng viên nữ mỗi tháng, với α một phía 0.05, lực 0.80 và DI nền 0.91. Đây là cận dưới vì công thức coi tỷ lệ duyệt nam đã biết.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo DI, tỷ lệ của từng giới, số mẫu và KTC hằng tháng. Gộp lũy kế các tháng có cùng cấu hình và quy trình để có đủ lực, tách cửa sổ khi đổi ngưỡng hoặc nguồn. Điều tra ngay tín hiệu dừng, giữ cả kết quả đề xuất và quyết định cuối.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp tháng có thể che sự cố ngắn như T4. [3] 240 phép kiểm cần xử lý đa kiểm định trước khi diễn giải hai p-value nhỏ. [5] Chênh DI chưa có phân tích độ bất định và thiết kế quy kết tác động của cập nhật. [6] Chọn ngưỡng sau khi xem dữ liệu làm sai mục tiêu cảnh báo định trước. [8] Đầu vào ổn định vẫn có thể đi cùng thay đổi cấu hình hoặc quan hệ điểm–nhãn. [10] p = 0.03 của một ô không qua hiệu chỉnh và không cho biết độ lớn để quyết định tạm dừng.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): 843, 6.128, 1.709, 29.775, tổng 38.455 lượt. [Wong và cộng sự, JAMA Internal Medicine](https://pmc.ncbi.nlm.nih.gov/articles/PMC8218233/)
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: 33.03% (843/2552) / 12.09% (843/6971) / 82.93% (29775/35903) / 8.27 (6971/843).
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Nếu điểm được tính sau khi bác sĩ đã nghi ngờ hoặc can thiệp, các chỉ định xét nghiệm hay điều trị có thể xuất hiện trong dữ liệu trước mốc gán nhãn theo hồ sơ. Điểm dựa vào tín hiệu nhận diện sẵn nên AUC có thể cao hơn so với bài toán cảnh báo sớm.
- Một lý do AUC theo khung giờ bị lệch: Cùng một ca cho nhiều điểm phụ thuộc và ca nằm viện lâu được tính nhiều lần. Nhiều khung giờ ít rủi ro dễ làm loãng vài cảnh báo sai vốn vẫn tạo gánh nặng theo từng lượt nhập viện.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM theo dõi tỷ lệ cảnh báo chuẩn hóa có thể phát hiện xu hướng tăng. Kiểm định hai tỷ lệ trước và sau định lượng độ chênh tại hai mốc.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Tăng 11.16 điểm phần trăm (20.55% − 9.38% theo tỷ lệ chưa làm tròn). KTC Wald [10.04, 12.29] điểm phần trăm, dùng giả định độc lập của bài tính.
- Tuần CUSUM báo động: Tuần +7, S⁺ = 5.790 vượt h = 5, lấy tỷ lệ gộp của 6 tuần đầu làm p₀ = 0.08988 và độ lệch chuẩn nhị thức theo mẫu số từng tuần. Tín hiệu tăng trong dữ liệu gộp xuất hiện trước mốc Michigan tạm dừng cảnh báo tháng 4/2020. [Wong và cộng sự, JAMA Network Open](https://pmc.ncbi.nlm.nih.gov/articles/PMC8605481/)
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Với tương quan dương giữa ngày của cùng bệnh nhân, cỡ mẫu hiệu dụng giảm, sai số chuẩn lớn hơn và p-value thường lớn hơn ước lượng theo độc lập. Bảng gộp không đủ để tính lại sai số theo cụm bệnh nhân.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Tỷ lệ cảnh báo tăng cho thấy phân phối đầu ra đổi. Cơ cấu bệnh nhân thay đổi là giả thuyết trôi đầu vào có cơ sở, cần xem phân phối đặc trưng. Muốn biết trôi khái niệm hay hiệu năng suy giảm cần nhãn sepsis và đối chiếu với điểm theo thời gian. [Wong và cộng sự, JAMA Network Open](https://pmc.ncbi.nlm.nih.gov/articles/PMC8605481/)

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Là quy tắc sàng lọc. T5 DI 0.83 có KTC chứa 0.80, còn T6 DI 0.62 có cả KTC dưới 0.80. Cần thông tin về mẫu và bất định để diễn giải.
- Rủi ro còn lại nếu bỏ báo cáo DI: Đội vận hành sẽ mất tín hiệu phát hiện chênh lệch. Khung disparate impact theo Title VII vẫn tồn tại. Với hệ thống thuộc phạm vi áp dụng, NYC Local Law 144 vẫn có yêu cầu kiểm toán thiên lệch và EU AI Act có yêu cầu giám sát sau triển khai đối với hệ thống rủi ro cao. [EEOC](https://www.eeoc.gov/newsroom/eeoc-approves-final-rule-rescinding-uniform-guidelines-employee-selection-procedures) · [NYC DCWP](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page) · [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689)
- Câu gửi Ủy ban: Chọn ngưỡng DI nội bộ theo mức chênh tác động có thể chấp nhận, lực kiểm định theo cỡ mẫu, kết quả kiểm định độc lập và kế hoạch ứng phó, rồi ghi trước vào sổ.
