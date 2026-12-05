# Data card – UCI Wine Quality (rượu vang đỏ)

## Nguồn và giấy phép
- **Nguồn gốc:** P. Cortez, A. Cerdeira, F. Almeida, T. Matos, J. Reis (2009). *Modeling wine preferences by data mining from physicochemical properties.* Decision Support Systems, 47(4), 547–553.
- **Kho lưu trữ:** UCI Machine Learning Repository, bộ “Wine Quality” (dataset 186), hiến tặng 2009. Giấy phép **CC BY 4.0** (cần ghi nguồn khi dùng).
- **Bản dùng trong repo:** file `data/winequality-red.csv` được tải từ bản sao công khai trên GitHub (kho `plotly/datasets`), dấu phân cách `,`. Số dòng (1599) và số mẫu mỗi mức điểm khớp mô tả của bộ UCI gốc. Dùng `src/download_data.py` để đối chiếu với file gốc UCI.

## Thu thập
Mẫu rượu vang đỏ Vinho Verde ở miền bắc Bồ Đào Nha. Đặc trưng là kết quả xét nghiệm hóa lý; nhãn `quality` là điểm cảm quan (trung vị của ít nhất 3 đánh giá của chuyên gia, thang 0–10). Không có dữ liệu về giống nho, nhãn hiệu, giá bán hay mã lô.

## Thành phần
- 1599 dòng × 11 đặc trưng liên tục + 1 nhãn; **không có giá trị thiếu** (0 ô trống).
- **240 dòng trùng hoàn toàn** đã bị loại → còn **1359** dòng dùng để phân tích.
- Phân phối nhãn (sau khi bỏ dòng trùng): xem `results/figures/fig1_quality_distribution.png`. Nhãn tập trung ở điểm 5–6; điểm 3 và 8 rất hiếm (lớp mất cân bằng).

## Các biến (theo tài liệu mô tả của bộ dữ liệu; hãy đối chiếu đơn vị với file `winequality.names` trên UCI)
| Biến | Ý nghĩa |
|---|---|
| fixed acidity | độ acid cố định (g/dm³, tính theo acid tartaric) |
| volatile acidity | độ acid bay hơi (g/dm³, tính theo acid acetic) |
| citric acid | acid citric (g/dm³) |
| residual sugar | đường dư (g/dm³) |
| chlorides | clorua (g/dm³, tính theo NaCl) |
| free sulfur dioxide | SO₂ tự do (mg/dm³) |
| total sulfur dioxide | SO₂ tổng (mg/dm³) |
| density | khối lượng riêng (g/cm³) |
| pH | độ pH |
| sulphates | sunfat (g/dm³, tính theo K₂SO₄) |
| alcohol | độ cồn (% thể tích) |
| quality | điểm chất lượng cảm quan 0–10 (biến mục tiêu) |

## Tiền xử lý đã thực hiện (nhật ký đầy đủ ở `results/cleaning_log.json`)
1. Kiểm tra giá trị thiếu: không có.
2. Xóa 240 dòng trùng hoàn toàn **trước khi chia train/test** để tránh rò rỉ.
3. Không xóa ngoại lai (là mẫu thật); chuẩn hóa (StandardScaler) chỉ áp dụng trong pipeline cho Ridge, học từ phần train.

## Rủi ro và thiên lệch
- Chỉ một loại rượu, một vùng; nhãn chủ quan; các lớp ở hai đầu thang rất ít mẫu.
- Có thể còn mẫu gần trùng (đo lặp cùng lô) vì không có mã lô.
- Không chứa dữ liệu cá nhân.
