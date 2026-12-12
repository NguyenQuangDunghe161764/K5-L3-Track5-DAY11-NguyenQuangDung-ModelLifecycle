# Phần C · 1. Ước lượng hiệu năng không cần nhãn (CBPE)

> Hiệu chỉnh xác suất bằng hồi quy đẳng trương trên T1 (800 hồ sơ có nhãn). Mỗi hồ sơ đóng góp xác suất mô hình đúng: p nếu đề xuất DUYET, 1 − p nếu TU_CHOI. Trung bình các xác suất đó là độ chính xác ước lượng, tính được ngay khi có điểm, chưa cần nhãn.

| Tháng | Ngưỡng đang chạy | Độ chính xác ước lượng (CBPE) | Độ chính xác thật (khi nhãn về) | Chênh (ước lượng − thật) |
|---|---|---:|---:|---:|
| T1 | 0.50 | 0.720 | 0.711 | +0.008 |
| T2 | 0.50 | 0.727 | 0.723 | +0.005 |
| T3 | 0.50 | 0.713 | 0.685 | +0.028 |
| T4 | 0.50 | 0.780 | 0.566 | +0.214 |
| T5 | 0.50 | 0.711 | 0.640 | +0.071 |
| T6 | 0.58 | 0.698 | 0.664 | +0.034 |

Đọc bảng: CBPE chỉ đúng khi quan hệ giữa điểm và nhãn không đổi so với tham chiếu (không trôi khái niệm) và dữ liệu mới không rơi vào vùng mô hình chưa thấy. Tháng nào chênh lớn là tháng giả định đó bị vi phạm.
