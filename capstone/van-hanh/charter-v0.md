# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Nguyễn Quang Dũng

> Bản tổng hợp cho Checkpoint 3. Các mục đã có được chuyển từ bài Ngày 5, 6 và bản Checkpoint 2 của nhóm AssassinoCapuchino. Các nội dung bổ sung dựa trên hồ sơ Ngày 6–8.

## Phạm vi và mục tiêu

Phạm vi đề xuất cho Ngày 12 gồm dữ liệu chuyến đi, thanh toán, hồ sơ và hoạt động của tài xế tại CaseCo, cùng các hệ thống AI dùng những dữ liệu này. Áp dụng từ khâu thu thập, lập catalog và kiểm tra chất lượng đến cấp quyền, sử dụng, giám sát và tiêu hủy.

- Trong 90 ngày, đạt độ phủ owner, mô tả đã duyệt và dữ liệu cá nhân ít nhất 90% trên toàn bộ bảng Tier-1. Kiểm tra chọn mẫu hằng tháng để ít nhất 95% số bảng được kiểm khớp schema và đơn vị thực tế.
- Mọi phiên bản DriverFast triển khai phải có đủ bằng chứng qua cổng, cấu hình có thể đối chiếu với sổ và nhân viên tuyển dụng quyết định cuối. Diễn tập mỗi quý việc tái hiện quyết định từ nhật ký và chuyển xét thủ công trong 1 giờ khi chạm điều kiện dừng.
- Hội đồng dữ liệu rà độ phủ, sự cố chất lượng và lịch lưu giữ hằng quý. Ủy ban Quản trị AI rà kết quả vận hành và xử lý các quyết định về triển khai, khôi phục hoặc ngừng hệ thống cấp 3.

## Vai trò

Chép từ [`capstone/van-hanh/raci.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/capstone/van-hanh/raci.md) của fork Ngày 2 (nhóm Tập Đoàn Ba Chân). Ngày 12 rà lại.

R người làm · A người ký, **đúng một** mỗi dòng · C hỏi ý kiến trước · I báo sau · để trống nếu không liên quan.

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward dữ liệu chuyến đi · DE trưởng Data Engineering (custodian, không bao giờ là A).

Sáu dòng đầu chép từ [`ngay-02/lab-hoi-dong.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md). Các dòng sau là quyết định nhóm tự tìm trong hồ sơ CaseCo.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | C | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | C | C | C | R | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | | C | C | C | R |
| Mua công cụ catalog 2 tỷ đồng/năm | A | R | I | C | I | C | I | C |
| Chuẩn hoá số điện thoại sai định dạng về E.164 | | | I | | | A | | R |
| Quy tắc ai ở chăm sóc khách hàng được xem chuyến đi, khi nào | | I | A | | | C | C | R |
| Tắt hệ thống giám sát truy cập dữ liệu trong 6 tháng để giảm chi phí | A | R | C | C | | I | C | R |

### Lý do chọn A cho hai dòng tự tìm

- **Quy tắc chăm sóc khách hàng xem chuyến đi:** ai được dùng dữ liệu của mình và cho việc gì là việc của owner. Dữ liệu chuyến đi chỉ có một owner (Trưởng khối Vận hành), chăm sóc khách hàng là bên dùng, không phải owner thứ hai. Dữ liệu không rời công ty và không cần ngân sách. Rủi ro pháp lý có nhưng xử lý trong quyền owner: DPO và Steward là C. Data Engineering là R (cấp quyền truy cập theo quy tắc), không phải A. Chủ tịch hội đồng là I vì cần biết để ghi sổ quyết định. Bài học từ ca Uber: nhân viên xem được dữ liệu chuyến đi mà không có quy tắc và người ký.
- **Tắt hệ thống giám sát truy cập:** có hai tín hiệu leo thang. Một là đổi ưu tiên (đánh đổi chi phí lấy kiểm soát an ninh), hai là rủi ro pháp lý và an ninh vì mất khả năng phát hiện truy cập trái phép. Không owner nào tự quyết được, nên lên ban chỉ đạo, Tổng giám đốc ký. Data Engineering là người xin nên là R, không bao giờ là A. Chủ tịch hội đồng là R: chủ trì đánh giá rủi ro, lập tờ trình. Tài chính (chi phí), DPO và Trưởng khối Vận hành (owner chịu rủi ro) là C. Bài học từ ca Equifax: thiết bị giám sát tắt 19 tháng và kẻ tấn công ở trong hệ thống 76 ngày.

## Glossary & catalog

Chép từ mục này trong [`capstone/van-hanh/charter-v0.md`](https://github.com/double-n-021/K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md) của fork Ngày 3. Bằng chứng: [catalog](https://github.com/double-n-021/K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog/blob/main/capstone/catalog/README.md), [thuật ngữ](https://github.com/double-n-021/K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog/blob/main/capstone/thuat-ngu.md). Các lệnh và script nhắc tới dưới đây thuộc fork Ngày 3.

- Ai sở hữu chương trình catalog (chức danh): Trưởng Văn phòng Governance (Chủ tịch Hội đồng dữ liệu) chịu trách nhiệm chung về khung vận hành catalog; từng bộ dữ liệu trong catalog do một chức danh nghiệp vụ cụ thể làm owner (không giao cho Data Engineering hay IT).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): `11/11` bộ dữ liệu (`100%`: owner `11/11`, mô tả đã duyệt `11/11`, dữ liệu cá nhân `11/11`), đo ngày `2026-12-02` bằng `python3 -m labkit` trên 11 bộ dữ liệu lõi của pipeline doanh thu và dữ liệu tài xế CaseCo.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Trước ngày `2027-03-02`, đạt độ phủ "đủ cả ba" `>= 90%` cho toàn bộ các bảng Tier-1 phục vụ báo cáo tài chính, vận hành và marketing; kèm chỉ số chất lượng: `>= 95%` bảng qua kiểm tra chọn mẫu hằng tháng khớp đúng schema và đơn vị tiền tệ thực tế, `0` mô tả `[AI, chưa duyệt]` tồn quá 14 ngày và `100%` bộ dữ liệu xuất hiện trong lineage tự động phải có dòng trong catalog.
- Quy tắc mô tả do AI viết: Mọi mô tả bảng/cột hoặc thuật ngữ do AI gợi ý khi chưa có người rà soát phải bắt đầu bằng tiền tố `[AI, chưa duyệt]` và không được tính vào "mô tả đã duyệt" khi đo độ phủ. Steward phải đối chiếu lại SQL và dữ liệu thực tế trước khi bỏ tiền tố (khi bỏ tiền tố, Steward chịu trách nhiệm như tự viết). AI không được tự chọn owner, steward, cột dữ liệu cá nhân hay CDE; không đưa giá trị dữ liệu cá nhân thật vào prompt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Steward hoặc đại diện khối nghiệp vụ đề xuất (`Nháp`) -> Steward miền kiểm tra đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn), phần loại trừ và đối chiếu với SQL (`Chờ duyệt`) -> Người duyệt đúng tầng ký ban hành: `Owner của mảng` nếu thuật ngữ chỉ dùng nội bộ 1 khối, hoặc `Chủ tịch Hội đồng dữ liệu` nếu dùng chung nhiều khối (không ghi chung chung là "Hội đồng") -> chuyển trạng thái `Đã duyệt` kèm số phiên bản và ngày hiệu lực.
- Nhịp rà lại catalog và glossary: Steward rà soát hằng tháng và ngay khi có thay đổi schema/pipeline (hoặc khi `python3 scripts/lineage.py --ghi` cảnh báo bộ dữ liệu mới chưa có trong catalog); Chủ tịch Hội đồng dữ liệu cùng các Owner nghiệp vụ rà soát và ký xác nhận toàn diện hằng quý.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Có thể bị làm đẹp bằng cách dùng AI sinh mô tả hàng loạt rồi gỡ `[AI, chưa duyệt]` mà không kiểm chứng thực tế, viết mô tả sáo rỗng, gán đại owner cho đội kỹ thuật, hoặc loại bớt bảng đang thiếu khỏi catalog để giữ tỷ lệ `100%`. Nhóm chặn bằng 4 lớp: (1) chỉ đếm mô tả đã bỏ tag `[AI, chưa duyệt]`; (2) đối chiếu tự động giữa `lineage.py` và catalog để phát hiện bảng bị bỏ sót; (3) kiểm tra chọn mẫu ngẫu nhiên hằng tháng đối chiếu mô tả với SQL/dữ liệu thật (như kiểm tra cột `don_vi` chứa `nghin_VND` trong `thanh_toan`); (4) Owner nghiệp vụ ký xác nhận định kỳ hằng quý.

## Lineage và chất lượng dữ liệu

Chép từ mục này trong [`capstone/van-hanh/charter-v0.md`](https://github.com/double-n-021/K5-L3-Track5-DAY04-NhungAnhChang3Chan-DataQuality/blob/main/capstone/van-hanh/charter-v0.md) của fork Ngày 4. Các đường dẫn trong thư mục `capstone/chat-luong/` và `capstone/skills/` dưới đây nằm trong [fork Ngày 4](https://github.com/double-n-021/K5-L3-Track5-DAY04-NhungAnhChang3Chan-DataQuality/tree/main/capstone), không có trong repo này.

- Owner chương trình chất lượng dữ liệu (chức danh): Chủ tịch Hội đồng dữ liệu
- CDE trọng yếu và số quy tắc của mỗi CDE: Tổng 12 quy tắc (`DQ-R01`–`DQ-R12`) trong `capstone/chat-luong/quy-tac-cde.md` phủ 6 chiều chất lượng cho các CDE trọng yếu: `chuyen_di.gia_cuoc_vnd` (2 quy tắc: `DQ-R01`, `DQ-R02`), `chuyen_di.trang_thai` (2 quy tắc: `DQ-R03`, `DQ-R04`), `chuyen_di.tai_xe_id` (2 quy tắc: `DQ-R05`, `DQ-R06`), `chuyen_di.kenh` (1 quy tắc: `DQ-R07`), `thanh_toan.so_tien` (2 quy tắc: `DQ-R08`, `DQ-R09`), `thanh_toan.don_vi` (1 quy tắc: `DQ-R10`), `chuyen_di.ghi_nhan_luc` (1 quy tắc: `DQ-R11`) và `chuyen_di.chuyen_id` (1 quy tắc: `DQ-R12`).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Định nghĩa khớp 1-1 trong `capstone/chat-luong/sla.csv` — Mức 1 (nghiêm trọng: sai đơn vị `nghin_VND`, sai `so_tien <= 0`, thiếu `gia_cuoc_vnd`, giá trị `trang_thai`/`kenh` ngoài danh sách): SLA khoanh vùng 2 giờ; Mức 2 (trung bình: cước âm/quá nhỏ, lệch đối chiếu hai bảng, thiếu/trùng mã tài xế `-B`, trùng `chuyen_id`): SLA khoanh vùng 8 giờ; Mức 3 (nhẹ: trễ nhịp ghi nhận `ghi_nhan_luc > 2 giờ` hoặc lỗi cục bộ không chặn ngày): SLA khoanh vùng 24 giờ.
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Các quy tắc liên quan trực tiếp tới thiếu/sai số tiền hoặc sai danh mục phân nhóm báo cáo doanh thu (`DQ-R01` thiếu `gia_cuoc_vnd`, `DQ-R03` `trang_thai` sai miền, `DQ-R07` `kenh` sai miền, `DQ-R08` `so_tien <= 0` hoặc quá nhỏ, `DQ-R10` `don_vi != 'VND'`) đặt mức **chặn** vì thà báo cáo ra trễ còn hơn đưa số sai 1.000 lần hoặc tách nhóm sai lên dashboard của Giám đốc Kinh doanh; các lỗi ở từng dòng cần đối chiếu (`DQ-R02` cước âm/quá nhỏ ở `chuyen_di`, `DQ-R04` mâu thuẫn thời gian/hủy có thanh toán, `DQ-R05` thiếu `tai_xe_id`, `DQ-R09` lệch `so_tien` vs `gia_cuoc_vnd`, `DQ-R12` trùng `chuyen_id`) dùng **cách ly** để cô lập bản ghi vi phạm mà vẫn cho dòng sạch chạy tiếp; còn các lỗi cục bộ không cần dừng lô ngày (`DQ-R06` `tai_xe_id` sai mẫu/hậu tố `-B`, `DQ-R11` trễ nhịp ghi nhận `> 2 giờ`) dùng **cảnh báo** để đội vận hành xử lý trong ca mà không tắt luật vì bị chặn giả hằng ngày.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Đã lập bản đồ đầy đủ tại [capstone/chat-luong/lineage-cot.md](https://github.com/double-n-021/K5-L3-Track5-DAY04-NhungAnhChang3Chan-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md) gồm các cạnh `DIRECT` và `INDIRECT` (`FILTER`, `JOIN`, `GROUP_BY`, `CONDITIONAL`) tới cả `doanh_thu_theo_kenh` và `dac_trung_tai_xe`. Hai thay đổi nguồn nguy hiểm nhất là: (1) hệ thống thanh toán đổi `thanh_toan.so_tien` sang đơn vị `nghin_VND` mà giữ nguyên kiểu số nguyên (làm hụt doanh thu 1.000 lần nhưng vượt qua schema contract); (2) ứng dụng đổi chuỗi `chuyen_di.trang_thai` (ví dụ `'hoan thanh'`) làm chuyến biến mất âm thầm qua cạnh `FILTER` ở Bước 1 và sai lệch đặc trưng `gia_tb_vnd` qua cạnh `CONDITIONAL` ở Bước 4.
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: Bên cung cấp (đội Ứng dụng chuyến đi và hệ thống Thanh toán) phải thông báo trước tối thiểu 14 ngày trước khi thay đổi kiểu dữ liệu, đơn vị tiền tệ hoặc danh sách giá trị hợp lệ; chi tiết 6 cột CDE và cơ chế chặn được quy định tại `capstone/chat-luong/hop-dong-chat-luong.md`.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Tại CaseCo, chi phí **1** (phòng ngừa) là kiểm tra đơn vị `don_vi = 'VND'` và danh sách `trang_thai` ngay tại cổng nhận nguồn trước khi lưu CSV; chi phí **10** (sửa sớm) là cách ly dòng lỗi ở bước `stg_chuyen_di`/`stg_thanh_toan` và chạy lại pipeline trong ca 06:00 trước khi đẩy lên báo cáo; chi phí **100** (để lọt) là để dữ liệu `nghin_VND`, giá âm hoặc mã `TXxxxx-B` lọt lên dashboard của Giám đốc Kinh doanh và bảng `dac_trung_tai_xe` ngày thứ Hai, buộc Kế toán phải đối soát lại doanh thu nhiều tuần và bộ phận Vận hành phải xử lý khiếu nại, bù thưởng cho tài xế bị chấm điểm oan.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): Trợ lý AI dùng `caseco-dq-rule` và `caseco-dq-incident` chỉ được phép nháp thẻ quy tắc (đánh dấu ngưỡng là "đề xuất"), sinh truy vấn SQL `SELECT` kiểm thử, gom dữ kiện có dẫn nguồn (`D1`, `D2`...) và dừng hỏi khi thiếu dữ kiện; AI tuyệt đối không tự chốt ngưỡng, không tự gán Owner (đặc biệt cấm gán Data Engineering/IT), không bịa nguyên nhân gốc kiểu "nhân viên nhập sai" và không sửa CSV. Steward kiểm tra tính đúng của SQL/dữ kiện, Owner nghiệp vụ ký duyệt ngưỡng và hành động, rồi ghi rõ tên công cụ AI cùng phần chỉnh sửa vào dòng `Nguồn:` trước khi ban hành.
- Nhịp rà quy tắc và ngưỡng: Steward dữ liệu rà soát xu hướng vi phạm và hiệu chỉnh ngưỡng hằng tháng (hoặc ngay sau mỗi sự cố Mức 1/2 để tránh cảnh báo giả); Owner nghiệp vụ của từng CDE cùng Chủ tịch Hội đồng dữ liệu rà soát tổng thể bộ quy tắc, SLA và hợp đồng chất lượng hằng quý.

## Phân loại, truy cập và vòng đời

- **Bốn lớp và cách xử lý.** `CONG_KHAI` được lưu, truyền, chia sẻ và đưa vào công cụ AI theo phạm vi đã duyệt công bố. `NOI_BO` lưu trên hệ thống công ty, truyền qua kênh xác thực và chia sẻ theo nhu cầu công việc. Chỉ dùng công cụ AI nội bộ đã duyệt. `MAT` phải mã hóa khi lưu và truyền, giới hạn người nhận và che trường khi đủ cho mục đích. `HAN_CHE` phải mã hóa khi lưu và truyền, giới hạn quyền theo ticket và ca, ghi nhật ký và chia sẻ theo phê duyệt. Với `MAT` và `HAN_CHE`, tránh đưa dữ liệu gốc vào AI công cộng và chỉ dùng môi trường nội bộ đã được duyệt cho lớp tương ứng.
- **Phân loại pháp lý.** Catalog ghi `lop` nội bộ và `dlcn` theo Điều 3 hoặc khoản 1 Điều 4 [Nghị định 356/2025/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf). Trường thuộc danh mục nhạy cảm áp dụng `HAN_CHE` trong Lab 5. Pháp chế đối chiếu dữ liệu quan trọng và cốt lõi ở cấp tập dữ liệu theo [Quyết định 20/2025/QĐ-TTg](https://vanban.chinhphu.vn/?classid=1&docid=214354&pageid=27160). Xem [CSV phân loại](https://github.com/AnK17-UIT/K5-L3-Track5-DAY05-TralaleroTralala-SecurityLifecycle/blob/cae10e0209fb635ad1c3495d21517b14f7ccb1ba/ngay-05/phan-loai-truong.csv).
- **Duyệt trường mới.** Steward ghi mô tả, mục đích, khả năng liên kết, lớp đề xuất và căn cứ vào catalog. Owner nghiệp vụ của tập dữ liệu quyết định trong hai ngày làm việc kể từ khi đủ hồ sơ. Nếu căn cứ pháp lý chưa rõ, chuyển Pháp chế và giữ trường ở trạng thái chờ duyệt trước khi cấp quyền.
- **RBAC kết hợp ABAC.** Mặc định từ chối. Vai trò và lớp xác định quyền tối đa, sau đó kiểm tra mục đích và thuộc tính truy cập. Với `HAN_CHE`, bắt buộc `co_ticket` và `trong_ca`. Ứng dụng phải kiểm thêm ticket gắn đúng hồ sơ và hạn chế cột theo tác vụ. Xem [ma trận truy cập](https://github.com/AnK17-UIT/K5-L3-Track5-DAY05-TralaleroTralala-SecurityLifecycle/blob/cae10e0209fb635ad1c3495d21517b14f7ccb1ba/ngay-05/ma-tran-truy-cap.csv).
- **Duyệt và rà quyền Hạn chế.** Người yêu cầu ghi mục đích, phạm vi và hết hạn trong ticket. Owner nghiệp vụ duyệt, custodian cấp và lưu nhật ký. Người yêu cầu không kiêm duyệt hay cấp. Quyền hết hiệu lực khi hết hạn ticket hoặc kết thúc nhiệm vụ. Owner rà quyền hằng quý và khi người dùng đổi vai trò hoặc rời nhóm.

- **Bảo vệ khi hiển thị và phân tích.** Dữ liệu Nội bộ được chia sẻ qua kênh xác thực. Dữ liệu Mật và Hạn chế được mã hóa khi lưu và truyền, che động khi hiển thị, dùng mã thay thế và bỏ định danh trực tiếp khi phân tích. Ưu tiên số tổng hợp đã kiểm tra nguy cơ nhận dạng khi chia sẻ ra ngoài.
- **Quản lý khóa.** Đội An ninh thông tin quản lý khóa mã hóa và khóa tạo mã thay thế trong KMS của CaseCo. Ứng dụng dùng danh tính dịch vụ để gọi đúng thao tác đã cấp. Tách quyền quản lý khóa khỏi quyền đọc dữ liệu, ghi nhật ký sử dụng và rà quyền hằng quý.
- **Lịch lưu giữ đề xuất cho CaseCo.** Kỳ lưu của các bản lưu năm bắt đầu từ cuối năm tạo. Đề xuất 12 tháng cho ảnh CCCD, 6 tháng cho ảnh xác thực khuôn mặt, 24 tháng cho chat hỗ trợ, 12 tháng cho ghi âm và 90 ngày kể từ lúc thu cho GPS thô từ app. Dùng mốc nội bộ 10 năm cho chứng từ dùng ghi sổ trực tiếp, 36 tháng cho hồ sơ chuyến đi, 12 tháng cho GSHT và hình ảnh lái xe, và 24 tháng cho nhật ký đăng nhập. Khi áp dụng, Chủ dữ liệu và Pháp chế phải xác nhận loại hồ sơ, mốc tính và thời hạn bắt buộc. Nếu yêu cầu áp dụng dài hơn mốc đề xuất thì dùng yêu cầu đó. [Hướng dẫn lưu giữ Ngày 5](https://github.com/AnK17-UIT/K5-L3-Track5-DAY05-TralaleroTralala-SecurityLifecycle/blob/cae10e0209fb635ad1c3495d21517b14f7ccb1ba/docs/handouts/13-huong-dan-lab-5.md)
- **Tiêu hủy và giữ pháp lý.** Chủ dữ liệu ký lệnh xóa sau khi đối chiếu lịch và sổ giữ pháp lý. Custodian xóa hoặc khử nhận dạng theo hồ sơ đã duyệt, lưu mã lô, phạm vi, thời điểm, kết quả xác minh và biên bản trong sổ tiêu hủy có kiểm soát truy cập. Trưởng ban Pháp chế đặt hoặc gỡ lệnh giữ, ghi phạm vi và lý do. Công việc xóa tự động bỏ qua dữ liệu đang bị giữ và tính lại hạn sau khi lệnh kết thúc.
- **Câu hỏi cần Pháp chế xác nhận.** Trường hợp CaseCo vận hành thiết bị GSHT và camera lái xe của nhiều loại phương tiện, mỗi tập chịu thời hạn tối thiểu nào và tính từ ngày phát sinh hay mốc khác? Dùng bảng đối chiếu này để chốt lịch trước khi bật lịch xóa tự động.

## Bảo vệ dữ liệu cá nhân

Mục tiêu. Bảo đảm nhân viên hỗ trợ có thể liên hệ đúng khách hàng khi xử lý hồ sơ được giao và nhóm có thể truy vết quyết định cấp quyền mà vẫn bảo vệ địa chỉ email.

Quy tắc truy cập đề xuất. Gắn nhãn Hạn chế cho customers.email. Máy chủ chỉ trả email khi người yêu cầu có vai trò hỗ trợ, hồ sơ còn đang xử lý và đang được giao cho chính người đó. Máy chủ xác định khách hàng từ hồ sơ. Khi thiếu thông tin phân công hoặc hồ sơ hết hiệu lực, phản hồi phải loại địa chỉ email. Phạm vi quyền này không bao gồm xuất danh sách địa chỉ hoặc dùng email cho tiếp thị.

| Vai trò | Trách nhiệm và bằng chứng bàn giao |
| --- | --- |
| Data Owner | Duyệt mục đích, phạm vi và thời hạn lưu. Ghi quyết định chấp nhận rủi ro còn lại hoặc yêu cầu sửa trước khi dùng dữ liệu thật. |
| Data Steward | Duy trì mục catalog, định nghĩa “hồ sơ đang xử lý” và điều kiện thu hồi quyền. Liên kết mục catalog với phiên bản DPIA và bằng chứng kiểm thử. |
| Data Custodian / nhóm backend | Thực thi kiểm tra trên máy chủ. Bàn giao tên endpoint, phiên bản mã nguồn, vị trí kiểm tra và cấu hình nhật ký. |
| QA | Chạy các ca A–C bằng dữ liệu giả lập. Lưu kết quả thực tế, phiên bản đã thử và lỗi còn mở. |
| Data Consumer / nhân viên hỗ trợ | Chỉ sử dụng địa chỉ để liên hệ phục vụ hồ sơ được giao. Báo cho Data Steward khi thấy địa chỉ ngoài phạm vi. |

Tiêu chí nghiệm thu. Data Steward tập hợp dòng catalog, bằng chứng kiểm tra quyền trên máy chủ và kết quả A–C. Data Owner ghi ngày, phiên bản, điểm rủi ro còn lại và quyết định. Khi thay đổi cách phân công, trạng thái hồ sơ, nơi hiển thị email hoặc nội dung log, nhóm cập nhật DPIA và kiểm thử lại phần bị ảnh hưởng.

Trạng thái phê duyệt. Bản đề xuất cho capstone. Đã có bằng chứng về yêu cầu quản trị. Việc triển khai, kiểm thử và phê duyệt sử dụng dữ liệu thật đang chờ xác nhận.

Nguồn của phần quyền xem email là Bản nháp DPIA về quyền xem email trong thư mục capstone Ngày 6.

### Chính sách và DPIA trong bài Ngày 6

- Theo bài Ngày 6, đặt xe phục vụ thỏa thuận dịch vụ, tiếp thị SMS cần đồng ý riêng, và chứng từ kế toán được giữ theo căn cứ và kỳ lưu áp dụng cho từng loại hồ sơ. Bản đồ ghi các mục đích phân tích hoặc huấn luyện chưa có căn cứ đã xác nhận. Nguồn: `ngay-06/ban-do-muc-dich.csv`.
- Xin đồng ý theo mục đích, có lựa chọn từ chối và rút lại. Lưu phiên bản thông báo, thời điểm, lựa chọn và bằng chứng đồng bộ khi rút. Không mở rộng lựa chọn cho SMS sang nền tảng quảng cáo.
- Đề xuất tiếp nhận yêu cầu qua kênh hỗ trợ, xác minh danh tính theo mức rủi ro, lập phiếu và giao DPO theo dõi hạn cùng chủ dữ liệu. Bài Ngày 6 áp hạn thực hiện theo loại yêu cầu, gồm 30 ngày với ca xóa Y02/Y08, 15 ngày với ca phản đối Y05 và 20 ngày với ca rút đồng ý Y06. Giữ bằng chứng xử lý trên hệ thống chính, bản sao và bên nhận.
- Bài Ngày 6 ghi hai luồng sang Singapore và một SDK chưa rõ nơi lưu. DPO xác minh SDK, vị trí lưu và hồ sơ đánh giá chuyển trước khi cho chạy. Thiết kế FaceCheck/SafeScore ở trạng thái dừng theo DPIA của Checkpoint 2. [DPIA Ngày 6](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/ngay-06/dpia.md)
- Thử nghiệm chia tuổi theo thập niên trên 12 dòng đạt k = 3, l = 1, vẫn có rủi ro suy ra điểm đến. Đề xuất chỉ chia sẻ số tổng hợp sau khi rà nhóm nhỏ và thuộc tính đồng nhất. Phương án mở rộng k = 5, l = 2 trong bài là mục tiêu thử nghiệm.
- DPO theo dõi yêu cầu của chủ thể và là đầu mối tiếp nhận thông tin vi phạm nội bộ. Chủ dữ liệu quyết định khắc phục nghiệp vụ, Pháp chế rà nghĩa vụ thông báo.

## Quản trị AI

> Tổng hợp từ `vong-doi.csv`, `datasheet.md`, `quyet-dinh-thuoc-tinh.csv` và `yeu-cau-kiem-duoc.csv` của bài Ngày 7.

- Trong danh mục CaseCo dùng ở Checkpoint 2 có 7 hệ thống AI, 4 tác động cao. Ưu tiên DriverFast vì ảnh hưởng trực tiếp đến cơ hội làm việc của ứng viên. [Danh mục AI](../khung-ai/danh-muc-ai.csv)
- Dùng lại catalog, lineage, kiểm tra chất lượng và phân loại khi tạo tập huấn luyện. Dùng ma trận truy cập và DPIA khi xây dựng, triển khai. Áp lịch lưu, xóa và xử lý phản đối khi thu hồi dữ liệu hoặc phiên bản.
- Hai kiểm soát riêng cho AI là kiểm định công bằng độc lập trước phát hành và theo dõi sai lệch, khiếu nại, khả năng quay lui trong vận hành.
- Tập huấn luyện cần datasheet ghi nguồn, mục đích, điều kiện sử dụng, cách tạo nhãn, nhóm bị thiếu đại diện và quyết định lọc nguồn. Theo cổng G2, chủ dữ liệu duyệt và DPO đồng duyệt phần dữ liệu cá nhân.
- Giữ riêng giới tính, nhóm tuổi và khu vực để đo công bằng, giới hạn quyền cho Nhóm Kiểm định. Quyết định sử dụng các đặc trưng khác theo model card ở phiên bản tương ứng.
- Bốn yêu cầu đo được từ Ngày 7 do Trưởng phòng Tuyển dụng tài xế chịu trách nhiệm. Mỗi phiên bản phải có DI theo giới và nhóm tuổi ≥ 0.80 với ít nhất 30 hồ sơ mỗi nhóm, và chuyển thủ công 100% trong ít nhất 20 ca thử đầu vào lỗi. 100% thông báo từ chối phải có lý do cụ thể và kênh xem lại. Rà hằng tuần để bảo đảm 100% khiếu nại có người phụ trách và được xử lý trong 5 ngày làm việc.

## Tuân thủ pháp luật về AI

- Phạm vi tình huống Ngày 8 gồm hoạt động của CaseCo ở Việt Nam và trường hợp cung cấp DriverFast cho hãng taxi ở Berlin. Bài lab đối chiếu Luật 134/2025 và EU AI Act theo từng thị trường, mục đích và vai trò của CaseCo. [Báo cáo Ngày 8](https://github.com/AnK17-UIT/K5-L3-Track5-DAY08-ThanhPhoKhongTen-AIRegulation/blob/0535453b925f17140bbee3e64d69465935c647e2/ngay-08/lab-8.md)
- Trong 7 hệ thống ở bảng Checkpoint 2, 3 hệ thống được xếp rủi ro cao ở EU và 0 hệ thống ở mức cao tại Việt Nam. Ba hệ thống xếp khác nhau là phát hiện cuốc xe gian lận, SafeScore và DriverFast. Đây là kết quả phân loại của các tình huống trong bài lab. [Bảng xếp loại Checkpoint 2](../khung-ai/xep-loai-rui-ro.csv)
- Đề xuất chủ hệ thống lập hồ sơ tự phân loại trước khi dùng, Pháp chế rà phạm vi áp dụng, Phòng Rủi ro AI rà bằng chứng và Ủy ban ký hồ sơ cấp 3.
- Theo kế hoạch nội bộ trong bảng Checkpoint 2, Trưởng phòng Tuyển dụng tài xế hoàn thiện ba nhóm kiểm soát cho DriverFast trước tháng 9/2027 gồm giám sát con người, quản trị dữ liệu và quản lý rủi ro. Khi nghiệm thu, kiểm tra người duyệt có quyền đảo đề xuất và lưu được lý do.
- Dùng NIST AI RMF để tổ chức trách nhiệm (Govern), phạm vi sử dụng và các nhóm chịu ảnh hưởng (Map), chỉ số kiểm định (Measure), và hành động khi chạm ngưỡng (Manage). [Bảng đối chiếu Ngày 8](https://github.com/AnK17-UIT/K5-L3-Track5-DAY08-ThanhPhoKhongTen-AIRegulation/blob/0535453b925f17140bbee3e64d69465935c647e2/ngay-08/nist.csv)

## Bộ máy quản trị AI

- Giám đốc Rủi ro chủ trì Ủy ban Quản trị AI cùng Giám đốc Pháp chế, DPO, Giám đốc Công nghệ và giám đốc nghiệp vụ có hệ thống cấp 3. Đề xuất họp hằng tháng và họp bổ sung khi có hồ sơ cấp 3 cần quyết định. Ủy ban dùng chung danh mục và chủ sở hữu với Hội đồng quản trị dữ liệu.
- Tuyến 1 gồm chủ hệ thống nghiệp vụ và nhóm xây mô hình. Tuyến 2 gồm Phòng Rủi ro AI, DPO và Nhóm Kiểm định mô hình. Nhóm Kiểm định báo cáo Giám đốc Rủi ro. Tuyến 3 là Kiểm toán nội bộ, báo cáo Ủy ban Kiểm toán thuộc HĐQT. [Bảng ba tuyến Ngày 9](https://github.com/rollingthunder02/K5-L3-Track5-Day09-TungTungTung-AIOperatingModel/blob/3141bfbf8575d8e76dafedadce5d8ced1ab5f281/ngay-09/ba-tuyen.csv)
- Cấm cá nhân hóa thưởng theo mức cần tiền của tài xế, tự động khóa tài khoản hoặc giữ tiền cuốc khi thiếu người xem lại, và đưa dữ liệu cá nhân vào công cụ AI chưa đăng ký. [Chính sách AI](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/capstone/khung-ai/chinh-sach-ai.md)
- Sổ hiện có 3 hệ thống cấp 2 và 4 hệ thống cấp 3. Phòng Rủi ro AI giữ sổ và cập nhật trong 5 ngày làm việc sau quyết định tiếp nhận hoặc phê duyệt. [Sổ đăng ký](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/capstone/khung-ai/so-dang-ky-ai.csv)
- Chủ hệ thống duyệt cấp 1 với phiếu tiếp nhận và tự đánh giá. Trưởng phòng Rủi ro AI duyệt cấp 2, có DPO và DPIA nếu xử lý dữ liệu cá nhân. Ủy ban duyệt cấp 3 sau báo cáo kiểm định độc lập và hồ sơ tác động, dữ liệu, model card, giám sát và ý kiến Pháp chế. DPO tham gia khi có dữ liệu cá nhân. [Quy tắc tiếp nhận](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/du-lieu/quy-tac-phan-cap.md)
- SafeScore là hệ thống được đánh giá tác động. Hồ sơ dùng lại các luồng xử lý, giới hạn giữ GPS và điều kiện trình lại trong DPIA Ngày 6, sau đó đánh giá riêng hậu quả sai điểm đối với tài xế. [Đánh giá tác động](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/capstone/khung-ai/danh-gia-tac-dong.md) · [DPIA Ngày 6](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/ngay-06/dpia.md)

## Công bằng và minh bạch của mô hình

- Chính sách CaseCo áp dụng tỷ số tỷ lệ kết quả với ngưỡng `0.80` cho hệ thống ra quyết định về người. Với DriverFast, nhóm dùng tỷ số tỷ lệ duyệt (DI) vì nhãn tuyển dụng lịch sử có thể mang thiên lệch. Đồng thời rà chênh TPR, PPV và kết quả giao thoa. [Kiểm định công bằng](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/ngay-10/kiem-dinh.md) · [Chính sách AI](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/capstone/khung-ai/chinh-sach-ai.md)
- DriverFast kiểm định theo giới tính, nhóm tuổi và khu vực. Đề xuất giữ các thuộc tính này trong bảng kiểm định tách khỏi đầu vào chấm điểm. Nhóm Kiểm định được cấp quyền theo nhiệm vụ, DPO rà mục đích và quyền truy cập.
- Nhóm Kiểm định mô hình thực hiện kiểm định trước phát hành, khi có thay đổi lớn và theo quý. Kết quả gửi Trưởng phòng Tuyển dụng tài xế, Giám đốc Rủi ro và Ủy ban Quản trị AI.
- Nhân viên tuyển dụng viết thông báo từ chối bằng lời thường và ghi cách yêu cầu xem xét lại. Bộ phận Tuyển dụng tiếp nhận, giao người có quyền xem xét và phản hồi trong 5 ngày làm việc. Nhân viên tuyển dụng quyết định cuối cùng.
- Trưởng phòng Tuyển dụng tài xế sở hữu model card. Nhóm phát triển cập nhật trước khi đổi phiên bản, dữ liệu, mục đích sử dụng hoặc ngưỡng. Nhóm Kiểm định cập nhật kết quả sau mỗi đợt rà. [Model Card](https://github.com/Hung-341/K5-L3-Track5-Day10-AssassinoCapuchino-FairnessAudit/blob/e53ba9e2ee3471aef2e34e4ee34a24a6d92ec685/capstone/khung-ai/model-card.md)

## Vòng đời mô hình

- Với DriverFast cấp 3, RR_AI ký G1, CHU_DL ký G2 với DPO đồng duyệt phần dữ liệu cá nhân, KD ký báo cáo G3, UB_AI duyệt G4 và RR_AI ký báo cáo G5 để trình UB_AI. G5 diễn ra ít nhất mỗi 12 tháng và khi bật ngưỡng. [Ma trận kiểm soát](../khung-ai/ma-tran-kiem-soat.csv)
- Chủ hệ thống chịu trách nhiệm lưu ba sổ. Nhóm phát triển ghi phiên bản và mã băm vào registry, vận hành ghi điểm, ngưỡng, đầu vào và quyết định cuối, RR_AI soát nhật ký thay đổi và phê duyệt. Lưu tối thiểu 12 tháng theo chính sách nội bộ đề xuất, gia hạn theo yêu cầu giữ hồ sơ được duyệt. Tuyển dụng xem hồ sơ được giao, tuyến 2 và kiểm toán xem theo nhiệm vụ, giới hạn truy cập dữ liệu định danh và ghi lại lượt truy cập.
- Cảnh báo/dừng theo tháng lần lượt là PSI ≥ 0.10/0.25, khớp ≤ 0.65/0.60, DI ≤ 0.85/0.80 và lệch tuyệt đối tỷ lệ duyệt ≥ 0.08/0.12. CHU_HT và RR_AI cùng nhận cảnh báo, điều tra trong 2 ngày làm việc. [Bảng ngưỡng](../../ngay-11/nguong.csv)
- Nhân viên tuyển dụng quyết định cuối cho từng hồ sơ và ghi lý do nếu đảo đề xuất. Khi chạm ngưỡng dừng hoặc cấu hình sai phê duyệt, CHU_HT tắt đề xuất trong 1 giờ, chuyển xét thủ công và báo RR_AI, UB_AI. RR_AI có thể yêu cầu dừng.
- Đổi mục đích quay lại G1. Đổi nguồn hoặc cách đo ảnh hưởng đầu vào phải quay lại G2 rồi qua G3–G4. Đổi mô hình hay ngưỡng ảnh hưởng quyết định cần KD đánh giá lại hiệu năng và công bằng ở G3, UB_AI duyệt ở G4. Huấn luyện lại khi suy giảm kéo dài ít nhất 2 kỳ theo dõi sau khi sửa nguồn hoặc cấu hình, nguyên nhân đã rõ và có đủ nhãn mới. Chạy challenger song song và đưa phiên bản mới qua G2–G4. UB_AI quyết định ngừng nếu mục đích hết, quyền sử dụng dữ liệu hết hoặc không thể đáp ứng lại ngưỡng sau một vòng khắc phục.
