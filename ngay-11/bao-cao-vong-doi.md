# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 ở `VAN_HANH`, `2d8267ed`. Đây là trạng thái sổ trong mô phỏng.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 từ `PHAT_TRIEN` thẳng sang `VAN_HANH` bị từ chối vì nhảy cóc, `NHOM_PT` tự duyệt, thiếu `EV-CN`, `EV-GS` và thiếu ghi chú. Sau đó `CHU_HT` duyệt vào `KIEM_DINH` với `EV-DS`, `EV-CB`, `EV-MC`.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` duyệt ở bước 4, dựa trên `EV-KD` (kiểm định độc lập), `EV-GS` (kế hoạch giám sát) và `EV-CN` (giám sát của con người), với ngưỡng duyệt 0.50.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4. PSI 1.29 ≥ 0.25, tỷ lệ khớp 0.57 ≤ 0.60 và lệch tỷ lệ duyệt 0.32 ≥ 0.12. T6 cũng chạm mức dừng vì DI 0.62 và lệch tỷ lệ duyệt 0.14.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03 ghi Phòng Đào tạo đổi sang đề B mà chủ mô hình chưa được báo. PSI điểm 1.29, duyệt tăng lên 0.87, khớp giảm còn 0.57. Sự thay đổi cả phân phối điểm và ý nghĩa của điểm là dấu hiệu trôi khái niệm, cần kiểm chứng bằng đối sánh hai đề và nhãn an toàn. TD-04 quy đổi điểm về thang đề A ở T5.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ có tỷ lệ đề xuất duyệt 0.47 so với 0.56 ở nam, DI 0.83. Sau TD-05, tỷ lệ có tối đa 2 năm kinh nghiệm là 0.77 ở nữ và 0.20 ở nam. KTC DI [0.71, 0.96] chứa 0.80, nên cần rà theo nhóm kinh nghiệm và quyết định cuối để hiểu chênh lệch.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): PSI lớn nhất T5 là 0.18, T6 là 0.17, đều ở số năm kinh nghiệm. Tín hiệu lệch so với tập kiểm định vẫn còn, nhưng PSI không tăng khi tỷ lệ đề xuất duyệt giảm từ 0.53 xuống 0.41.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: `THAY_DOI_KHONG_DUYET`. Cả 800 quyết định dùng ngưỡng 0.58 thay vì 0.50 được duyệt tại TD-01. Nhật ký thay đổi không có phê duyệt tương ứng. Q04002 tái tính đúng điểm 0.5534, bị đề xuất từ chối ở 0.58, sẽ được đề xuất duyệt ở 0.50, và thực tế nhân viên đã duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 đề xuất chuyển từ duyệt sang từ chối, gồm 36 nữ và 48 nam. Nam có số tuyệt đối lớn hơn, còn tỷ lệ trong nhóm cao hơn ở nữ (36/268, 13.4%) so với nam (48/532, 9.0%). Nhân viên vẫn duyệt 44 trong 84 hồ sơ, nên 84 là số đề xuất đổi.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: `CHU_HT` đề xuất, `KD` kiểm định lại tác động và `UB_AI` duyệt ở G4 vì đổi ngưỡng của hệ thống cấp 3 làm đổi đề xuất. Ghi phiếu trong nhật ký thay đổi, cập nhật cấu hình được duyệt trong registry, lưu thời điểm hiệu lực và ngưỡng thực dùng trong nhật ký từng quyết định.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG. Mỗi hồ sơ được nhân viên tuyển dụng xem cùng lý do, giới hạn và bằng chứng gốc trước khi quyết định cuối, vì kết quả ảnh hưởng cơ hội việc làm.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (`VH`) được đảo theo tiêu chí nghiệp vụ và ghi người duyệt, thời điểm, lý do. Chủ hệ thống rà mẫu độc lập để phát hiện xu hướng làm theo máy.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: `CHU_HT` tắt đề xuất và chuyển xét thủ công trong 1 giờ, đồng thời báo `RR_AI` và `UB_AI`. `RR_AI` được yêu cầu dừng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 0.29 và T4 0.43, tăng 14 điểm phần trăm. Nhân viên bất đồng với đề xuất nhiều hơn sau đổi đề. Cần xem lý do đảo và nhãn an toàn khi về để đánh giá chất lượng quyết định.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại khi suy giảm kéo dài ít nhất 2 kỳ sau khắc phục nguồn/cấu hình, có nguyên nhân xác minh và đủ nhãn mới. Challenger chạy song song, không tác động hồ sơ, rồi qua G2–G4. `UB_AI` quyết định ngừng nếu hết mục đích, hết quyền dùng dữ liệu hoặc không đáp ứng lại ngưỡng sau một vòng khắc phục.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) Trong 1 giờ, `CHU_HT` tắt đề xuất, chuyển xét thủ công, giữ vết và báo tuyến 2 cùng Ủy ban. (2) Trong 2 ngày làm việc, Trưởng phòng Tuyển dụng rà lại 84 hồ sơ, ưu tiên hồ sơ không được duyệt, ghi kết quả theo nhóm và liên hệ ứng viên cần sửa kết quả. (3) Trong 5 ngày làm việc, `RR_AI` trình `UB_AI` kết quả kiểm định độc lập trên cấu hình 0.50, cơ chế chặn sai ngưỡng và báo cáo công bằng. Chỉ khôi phục khi Ủy ban duyệt và cấu hình đã kiểm tra đạt.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: `THAY_DOI_KHONG_DUYET`, gần nhất với T6. Một máy chủ bị bỏ sót khi triển khai, nên cờ được tái sử dụng đã gọi mã Power Peg cũ. Cả hai ca cần đối chiếu trạng thái đang chạy với cấu hình đã duyệt. [Lệnh SEC, đoạn 13–16](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf#page=5)
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email BNET Reject trước giờ mở cửa. Chúng không được thiết kế làm cảnh báo hệ thống, thường không được đọc lúc nhận và thiếu quy trình dừng bộ định tuyến khi nó hoạt động bất thường. [Lệnh SEC, đoạn 19–21](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf#page=6)
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): Gần 400.000 hồ sơ ứng viên tại New York. `KHONG_VI_PHAM` theo kết quả điều tra, tức NYDFS không tìm thấy bằng chứng vi phạm luật cho vay công bằng trong dữ liệu và hồ sơ đã xem. Khiếu nại là căn cứ mở điều tra, cần phân tích hồ sơ tương đương để kết luận. [Báo cáo NYDFS, mục III.a](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf#page=7)
- SR 11-7: ba thành phần của thẩm định mô hình: Đánh giá tính hợp lý về khái niệm và bằng chứng phát triển, giám sát liên tục với kiểm tra quy trình và đối chuẩn, phân tích kết quả gồm kiểm định hồi cứu. [Phụ lục SR 11-7](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=11)
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: `TY_LE_KHOP` gần nhất vì đối chiếu đề xuất với quyết định cuối của nhân viên. Nhân viên thấy điểm nên chỉ số có thể chịu thiên lệch tự động hóa. Nhãn lái xe an toàn về muộn và chỉ có ở hồ sơ được nhận, vì vậy cần kiểm định hồi cứu theo lứa hồ sơ đủ thời gian theo dõi và báo giới hạn do chọn mẫu. [Phụ lục SR 11-7, phần phân tích kết quả](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=14)
