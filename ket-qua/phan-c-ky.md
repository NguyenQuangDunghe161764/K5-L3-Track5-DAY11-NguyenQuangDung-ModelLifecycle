# Phần C · 3. Ký số cấu hình vận hành

> Mô phỏng OpenSSF Model Signing (OMS): một tuyên bố in-toto liệt kê đường dẫn + SHA-256 của từng file mô hình, kèm cấu hình vận hành được duyệt, rồi ký. Lab dùng HMAC-SHA256 với khóa bí mật chung; OMS thật dùng Sigstore (chứng thư ngắn hạn Fulcio + nhật ký minh bạch Rekor) hoặc khóa bất đối xứng.

> ⚠ Đang dùng khóa minh họa vì chưa đặt biến môi trường KHOA_KY_LAB11. Khóa thật không bao giờ nằm trong mã nguồn.

- Chữ ký trên tuyên bố: HỢP LỆ
- ket-qua/v2-mo-hinh.json: khớp (đã ký 0a9ef5cd5a54…, hiện tại 0a9ef5cd5a54…)
- du-lieu/driverfast-v2.txt: khớp (đã ký 85f539fd9d0f…, hiện tại 85f539fd9d0f…)

Kiểm cấu hình đang chạy với cấu hình đã ký (ngưỡng 0.50):

| Tháng | Ngưỡng trong nhật ký | Kết quả | Số quyết định bị lật so với ngưỡng đã ký |
|---|---|---|---:|
| T1 | 0.50 | chấp nhận | 0 |
| T2 | 0.50 | chấp nhận | 0 |
| T3 | 0.50 | chấp nhận | 0 |
| T4 | 0.50 | chấp nhận | 0 |
| T5 | 0.50 | chấp nhận | 0 |
| T6 | 0.58 | TỪ CHỐI chạy | 84 |

Đọc bảng: nếu hệ thống chỉ nạp cấu hình có chữ ký hợp lệ, tháng có ngưỡng khác ngưỡng đã ký sẽ không chạy được, thay vì được phát hiện sau một tháng qua chỉ số giám sát.
