# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4.
- Độ chính xác ước lượng và thật của tháng đó: 0.780 và 0.566, chênh +0.214. Độ chính xác trong bảng lấy quyết định cuối của nhân viên làm nhãn.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Giả định quan hệ điểm–nhãn ổn định và hiệu chỉnh từ T1 còn dùng được. TD-03 đổi sang đề B, có thể làm cùng một điểm bài kiểm tra biểu thị năng lực khác và thay đổi quan hệ giữa điểm mô hình và quyết định cuối.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: CBPE ước lượng độ khớp 0.698 dựa trên đề xuất thực tế và hiệu chỉnh từ T1, nên điểm ước lượng có thể phản ứng nhưng không xác minh được cấu hình. Mức ước lượng gần T5 (0.711) dù ngưỡng 0.58 lệch phê duyệt. Cần đối chiếu registry và chữ ký.

## 2 · Conformal

- q̂: 0.677 (giá trị in trong tệp kết quả là 0.6767).
- Tháng độ phủ thấp nhất và độ phủ: T4, 0.741.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ 0.848 so với nam 0.911.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Đổi đề tại TD-03 làm phân phối chung của điểm và nhãn khác tập hiệu chuẩn T1, nên điều kiện hoán đổi cho bảo đảm độ phủ chung không còn đáng tin. Độ phủ chung 90% cũng không bảo đảm riêng cho từng giới.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Kích thước tập dự đoán. Tập hai nhãn cho biết ca cần ưu tiên xem xét, 257 ca ở T4. Chỉ khi có nhãn mới tính độ phủ và độ phủ theo nhóm.

## 3 · Ký số

- Tháng bị từ chối chạy: T6. Nhật ký dùng 0.58, cấu hình được ký dùng 0.50.
- Số quyết định bị lật: 84 đề xuất duyệt thành từ chối.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Sửa thành 0.58 nhưng giữ nguyên HMAC làm chữ ký bị xác định là sai. Bộ kiểm thử lịch sử từ chối chạy cả sáu tháng với bản tuyên bố đã sửa.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Người kiểm có thể xác minh chữ ký bằng khóa công khai và nhận diện người ký qua chứng thư, không cần nắm khóa bí mật có thể ký. Sigstore còn hỗ trợ ghi bằng chứng ký trong nhật ký minh bạch. [OpenSSF Model Signing](https://openssf.org/projects/model-signing/)

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: Xác minh chữ ký, mã băm từng tệp, quyền người ký và cấu hình khi nạp để chặn phiên bản sai duyệt. Theo dõi CBPE trong lúc chờ nhãn và đối chiếu lại khi nhãn về vì trôi khái niệm có thể làm ước lượng lạc quan. Dùng tập conformal hai nhãn để ưu tiên rà kỹ trong quy trình người trong vòng, đo độ phủ chung và theo giới khi có nhãn vì bảo đảm phụ thuộc tính hoán đổi.
