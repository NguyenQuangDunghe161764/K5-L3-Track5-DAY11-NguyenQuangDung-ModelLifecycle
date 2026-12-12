# Phần C · 2. Dự đoán tuân thủ (split conformal)

> Hiệu chuẩn trên T1, n = 800, α = 0.1. Điểm không phù hợp s = 1 − p(nhãn đúng). q̂ = giá trị thứ ⌈(n+1)(1−α)⌉ = 721 của s đã sắp xếp = **0.6767**.
> Tập dự đoán của một hồ sơ = mọi nhãn có s ≤ q̂. Tập {DUYET, TU_CHOI} nghĩa là mô hình không đủ chắc: chuyển người xét.
> Bảo đảm lý thuyết: độ phủ ≥ 0.90 NẾU dữ liệu mới hoán đổi được (exchangeable) với dữ liệu hiệu chuẩn.

| Tháng | Độ phủ | Số ca tập hai nhãn (chuyển người) | Số ca tập rỗng | Độ phủ Nam | Độ phủ Nữ |
|---|---:|---:|---:|---:|---:|
| T1 | 0.902 | 379 | 0 | 0.911 | 0.848 |
| T2 | 0.900 | 352 | 0 | 0.912 | 0.811 |
| T3 | 0.885 | 381 | 0 | 0.902 | 0.771 |
| T4 | 0.741 | 257 | 0 | 0.754 | 0.657 |
| T5 | 0.861 | 382 | 0 | 0.903 | 0.784 |
| T6 | 0.877 | 366 | 0 | 0.889 | 0.854 |

Đọc bảng: độ phủ tháng nào rơi rõ dưới 1 − α là tháng dữ liệu không còn hoán đổi được với tham chiếu. Độ phủ chỉ đo được khi nhãn về; số ca chuyển người thì biết ngay lúc ra quyết định.
