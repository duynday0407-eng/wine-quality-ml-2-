# Model card – Dự đoán điểm chất lượng rượu vang đỏ từ chỉ số hóa lý

## Tổng quan
- **Nhiệm vụ:** hồi quy, dự đoán điểm chất lượng cảm quan (thang 0–10) của rượu vang đỏ Vinho Verde từ 11 chỉ số hóa lý.
- **Các mô hình được so sánh:** Ridge (baseline, có chuẩn hóa), Random Forest, Gradient Boosting (scikit-learn); thêm mức sàn “Mean” (luôn dự đoán trung bình).
- **Mô hình có RMSE test trung bình thấp nhất:** Random Forest. Chênh lệch giữa Random Forest và Gradient Boosting rất nhỏ và **không có ý nghĩa thống kê** trong thí nghiệm này (xem `results/paired_tests.csv`).
- **Dữ liệu huấn luyện:** 1087 mẫu train / 272 mẫu test mỗi lần chạy (sau khi bỏ 240 dòng trùng từ 1599 dòng gốc). Chi tiết: `data_card.md`.

## Cách huấn luyện và đánh giá
- Chia 80/20 phân tầng theo điểm; tinh chỉnh siêu tham số bằng 5-fold CV chỉ trên tập train, **cùng ngân sách** 10 cấu hình/mô hình; test dùng một lần.
- 3 lần chạy độc lập (seed 42, 43, 44). Chống rò rỉ: bỏ dòng trùng trước khi chia; kiểm tra 0 dòng test trùng train; scaler nằm trong pipeline.

## Kết quả trên tập test (trung bình ± độ lệch chuẩn qua 3 lần chạy)
| Mô hình | RMSE | MAE | R² |
|---|---|---|---|
| Mean (sàn) | 0.819 ± 0.000 | 0.692 ± 0.000 | -0.000 ± 0.000 |
| Ridge (baseline) | 0.671 ± 0.017 | 0.517 ± 0.006 | 0.329 ± 0.035 |
| Random Forest | 0.642 ± 0.006 | 0.499 ± 0.007 | 0.386 ± 0.012 |
| Gradient Boosting | 0.644 ± 0.011 | 0.502 ± 0.003 | 0.382 ± 0.021 |

Mức giảm RMSE tương đối so với Ridge:
- Random Forest: seed 42: 3.0% (CI95 -1.0% đến 6.7%) ; seed 43: 3.3% (CI95 -0.9% đến 7.8%) ; seed 44: 6.5% (CI95 2.6% đến 9.9%)
- Gradient Boosting: seed 42: 3.0% (CI95 -1.0% đến 6.8%) ; seed 43: 4.2% (CI95 0.4% đến 8.0%) ; seed 44: 4.7% (CI95 0.3% đến 8.4%)

**Giả thuyết H1** (giảm ≥ 10% và CI trên 0 ở cả 3 lần chạy): Random Forest – KHÔNG được ủng hộ (giảm trung bình 4.3%); Gradient Boosting – KHÔNG được ủng hộ (giảm trung bình 4.0%).

## Diễn giải
- Đặc trưng quan trọng nhất (permutation importance, seed 42): alcohol, sulphates, volatile acidity.
- Mô hình “co” dự đoán về giữa thang: dự đoán cao hơn thực tế ở điểm thấp, thấp hơn thực tế ở điểm cao (xem `results/error_by_class.csv`). Khi làm tròn, đúng hẳn điểm 60% mẫu test, lệch tối đa 1 điểm 97% (seed 42).

## Giới hạn và cách dùng đúng
- **Dùng cho:** học tập, minh họa quy trình đánh giá mô hình có đối chứng.
- **Không dùng cho:** thay thế đánh giá cảm quan của chuyên gia; dự đoán chất lượng rượu vang trắng, rượu từ vùng khác hoặc loại khác (ngoài phân phối huấn luyện).
- Cỡ mẫu nhỏ, nhãn chủ quan, lớp điểm 3 và 8 rất hiếm (dự đoán không đáng tin ở hai đầu thang), có thể còn mẫu gần trùng do không có mã lô.
- Chỉ 3 seed và không gian siêu tham số nhỏ; kết quả có thể thay đổi nếu tinh chỉnh nhiều hơn.
- Quan hệ đặc trưng – chất lượng chỉ là **liên hệ dự báo**, không phải quan hệ nhân quả.
- Tái lập: `python src/run_experiment.py` hoặc chạy `notebooks/DA10_wine_quality.ipynb`.
