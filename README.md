# Dự án 10 – So sánh Ridge, Random Forest, Gradient Boosting dự đoán chất lượng rượu vang đỏ

Sản phẩm nộp kèm tiểu luận cuối kỳ *Phương pháp nghiên cứu khoa học trong KHTN* (Dự án 10, ngành Công nghệ thông tin).
Đánh giá mô hình như một thí nghiệm có đối chứng: baseline đơn giản, ≥ 2 mô hình, k-fold CV, seed cố định, 3 lần chạy,
khoảng tin cậy, kiểm định khác biệt, kiểm soát rò rỉ dữ liệu, báo cáo cả kết quả âm tính.

## Câu hỏi và giả thuyết
Mô hình cây (Random Forest, Gradient Boosting) có giảm RMSE ≥ 10% so với Ridge khi dự đoán điểm chất lượng rượu vang đỏ từ 11 chỉ số hóa lý không?
Tiêu chí chấp nhận H1 được đặt trước khi chạy (xem notebook, mục 0).

## Kết quả chính (RMSE trên tập test, trung bình ± SD qua 3 lần chạy)
| Mô hình | RMSE |
|---|---|
| Mean (sàn) | 0.819 ± 0.000 |
| Ridge (baseline) | 0.671 ± 0.017 |
| Random Forest | 0.642 ± 0.006 |
| Gradient Boosting | 0.644 ± 0.011 |

Mô hình cây giảm RMSE trung bình khoảng 4% so với Ridge, thấp hơn ngưỡng 10% và khoảng tin cậy chứa 0 ở ít nhất một lần chạy
→ **H1 không được ủng hộ**. Đây là kết quả âm tính được báo cáo đầy đủ. Chi tiết: `results/` và `model_card.md`.

## Cấu trúc thư mục
```
data/winequality-red.csv        dữ liệu gốc (xem data_card.md về nguồn và giấy phép)
src/wine_ml.py                  hàm dùng chung: làm sạch, mô hình, tinh chỉnh, bootstrap, kiểm định
src/plots.py                    hàm vẽ hình
src/run_experiment.py           chạy toàn bộ và ghi vào results/
src/download_data.py            tải dữ liệu gốc UCI và đối chiếu
notebooks/DA10_wine_quality.ipynb  notebook tái lập từ dữ liệu gốc đến bảng kết quả
results/                        benchmark_all_runs.csv (mọi lần chạy), summary, paired_tests, hình, nhật ký làm sạch, môi trường
model_card.md, data_card.md     mỗi loại 1 trang
```

## Cách chạy
```bash
pip install -r requirements.txt
python src/run_experiment.py          # khoảng 2–3 phút trên 1 CPU; ghi vào results/
# hoặc mở notebooks/DA10_wine_quality.ipynb và chạy Restart & Run All
```
Seed cố định (42, 43, 44). Khác phiên bản thư viện có thể cho số lệch rất nhỏ; môi trường đã dùng ghi ở `results/environment.txt`.

## Lưu ý về dữ liệu và công cụ
- Bộ dữ liệu: Cortez và cs. (2009), UCI Wine Quality, CC BY 4.0. Cần ghi nguồn khi dùng.
- Dòng trùng hoàn toàn (240 dòng) bị xóa trước khi chia train/test để tránh rò rỉ.
- Mã nguồn được viết với sự hỗ trợ của công cụ AI; việc sử dụng được khai báo trong bản khai báo AI của tiểu luận.
