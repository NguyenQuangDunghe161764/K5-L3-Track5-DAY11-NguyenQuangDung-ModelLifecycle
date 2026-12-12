# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: T3 có PSI kinh nghiệm 0.17 và tỷ lệ khớp 0.69, phù hợp với thay đổi cơ cấu ứng viên sau TD-02 nên điều tra theo nhóm kinh nghiệm. T4 có PSI điểm 1.29 và tỷ lệ khớp 0.57 sau khi đổi đề ở TD-03, nên dừng đề xuất và kiểm tra thang điểm.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: T6 dùng ngưỡng 0.58 trên cả 800 hồ sơ, trong khi sổ và TD-01 xác nhận chỉ 0.50 được duyệt. Tái hiện phát hiện 84 đề xuất đổi. Nếu thiếu registry, vẫn thấy ngưỡng trong nhật ký nhưng mất mốc đã duyệt và mã băm để xác minh trọng số dùng lúc chấm.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Đề xuất xem lại cảnh báo DI 0.85, giữ làm tín hiệu sàng lọc nhưng quy định kèm số hồ sơ và KTC. T5 có DI 0.83 với KTC [0.71, 0.96], nên kích hoạt điều tra thay vì kết luận chênh lệch đã vượt 0.80. Áp dụng thử trên dữ liệu kỳ sau trước khi sửa quy tắc chính thức.

## Nguồn đã kiểm lại

- Cổng, vết kiểm toán và vai trò trong CaseCo. [Tóm tắt vòng đời](../du-lieu/tom-tat-vong-doi-mo-hinh.md) · [Vai trò](../du-lieu/vai-tro.csv) · [Nhật ký thay đổi](../du-lieu/nhat-ky-thay-doi.csv)
- Số liệu mô phỏng đối chiếu với [sổ đăng ký](../ket-qua/so-mo-hinh.json), [báo cáo giám sát](../ket-qua/theo-doi.md), [bảng áp ngưỡng](../ket-qua/canh-bao.md), [kết quả bootstrap DI](../ket-qua/phan-b-co-mau.md) và lệnh `tai_hien.py` cho T5, T6, Q04002.
- Đối chiếu ca thật với [lệnh SEC về Knight Capital](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf#page=6), [báo cáo NYDFS về Apple Card](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf#page=7) và [phụ lục hướng dẫn SR 11-7](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf#page=11).

## Ghi chú về bài làm

- Các ngưỡng vận hành, thời hạn xử lý và thời hạn lưu hồ sơ là đề xuất cho CaseCo trong lab. Mục 0 Phần B được điền trong workspace trước khi chạy kiểm định. Bản tệp ở thời điểm đó có SHA-256 `e7893deab1ff940c3cca223f8545671ca29e0da71e40e837bfca2701936b73f0`. Chưa có commit đăng ký trước riêng.
