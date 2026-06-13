# DỰ ĐOÁN NGUY CƠ MẮC BỆNH TIM MẠCH BẰNG HỌC MÁY

## 1. Giới thiệu đề tài

Dự án xây dựng mô hình học máy nhằm dự đoán nguy cơ mắc bệnh tim mạch dựa trên các thông tin cơ bản của bệnh nhân như tuổi, giới tính, chiều cao, cân nặng, huyết áp, cholesterol, glucose và một số thói quen sinh hoạt.

Đây là bài toán phân loại nhị phân:

* `0`: Không mắc bệnh tim mạch
* `1`: Mắc bệnh tim mạch

Trong lĩnh vực y tế, việc bỏ sót bệnh nhân thật sự có nguy cơ là lỗi nghiêm trọng. Vì vậy, dự án không chỉ sử dụng Accuracy mà còn tập trung vào các chỉ số như Recall, F2-score, PR-AUC, ROC-AUC và False Negative.

> **Lưu ý:** Mô hình chỉ phục vụ mục đích học tập và hỗ trợ sàng lọc ban đầu, không thay thế kết luận hoặc chẩn đoán của bác sĩ.

---

## 2. Mục tiêu dự án

Dự án được thực hiện nhằm:

* Khám phá và phân tích dữ liệu bệnh tim mạch.
* Kiểm tra missing value, dữ liệu trùng lặp và giá trị bất thường.
* Làm sạch các chỉ số y tế không hợp lý.
* Xây dựng thêm các đặc trưng có ý nghĩa y tế.
* So sánh nhiều mô hình phân loại.
* Tối ưu Random Forest và XGBoost bằng Optuna.
* Hiệu chỉnh xác suất dự đoán bằng Probability Calibration.
* Tối ưu threshold để tăng Recall và giảm False Negative.
* Giải thích mô hình bằng SHAP.
* Xây dựng giao diện demo bằng Gradio.

---

## 3. Bộ dữ liệu

Dự án sử dụng **Cardiovascular Disease Dataset**.

Bộ dữ liệu ban đầu có khoảng 70.000 bản ghi và các thuộc tính sau:

| Thuộc tính    | Ý nghĩa                                    |
| ------------- | ------------------------------------------ |
| `id`          | Mã định danh bản ghi                       |
| `age`         | Tuổi tính theo ngày                        |
| `gender`      | Giới tính: 1 = nữ, 2 = nam                 |
| `height`      | Chiều cao, đơn vị cm                       |
| `weight`      | Cân nặng, đơn vị kg                        |
| `ap_hi`       | Huyết áp tâm thu                           |
| `ap_lo`       | Huyết áp tâm trương                        |
| `cholesterol` | Mức cholesterol: 1, 2, 3                   |
| `gluc`        | Mức glucose: 1, 2, 3                       |
| `smoke`       | Hút thuốc: 0 = không, 1 = có               |
| `alco`        | Uống rượu/bia: 0 = không, 1 = có           |
| `active`      | Hoạt động thể chất: 0 = không, 1 = có      |
| `cardio`      | Biến mục tiêu: 0 = không bệnh, 1 = có bệnh |

Dataset không được đưa trực tiếp vào repository. Xem hướng dẫn tải dữ liệu tại:

```text
data/README.md
```

---

## 4. Tiền xử lý dữ liệu

Các bước tiền xử lý chính gồm:

1. Kiểm tra kích thước và kiểu dữ liệu.
2. Kiểm tra `NaN`, `null`, `inf` và `-inf`.
3. Kiểm tra dữ liệu trùng lặp.
4. Loại bỏ cột `id` vì không có ý nghĩa y khoa.
5. Kiểm tra miền giá trị của các biến phân loại.
6. Loại bỏ các giá trị y tế bất hợp lý:

   * Chiều cao quá thấp hoặc quá cao.
   * Cân nặng không hợp lý.
   * Huyết áp âm hoặc vượt phạm vi cho phép.
   * Huyết áp tâm thu nhỏ hơn huyết áp tâm trương.
   * BMI nằm ngoài phạm vi hợp lý.
7. Chia dữ liệu thành Train, Validation và Test bằng phương pháp random stratified split.
8. Fit các bộ biến đổi trên Train và chỉ transform Validation/Test để tránh data leakage.

---

## 5. Feature Engineering

Dự án tạo thêm các đặc trưng:

| Đặc trưng        | Công thức và ý nghĩa                   |
| ---------------- | -------------------------------------- |
| `age_years`      | Chuyển tuổi từ ngày sang năm           |
| `bmi`            | Cân nặng / chiều cao²                  |
| `pulse_pressure` | Huyết áp tâm thu − huyết áp tâm trương |
| `map`            | Huyết áp động mạch trung bình          |

Các đặc trưng mới được kiểm tra bằng Ablation Study để đánh giá xem chúng có thực sự cải thiện mô hình hay không.

---

## 6. Các mô hình được sử dụng

Các mô hình được huấn luyện và so sánh gồm:

* Dummy Classifier
* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

Trong đó:

* Dummy Classifier được dùng làm mô hình mốc.
* Logistic Regression là baseline dễ giải thích.
* Decision Tree học các quan hệ phi tuyến cơ bản.
* Random Forest kết hợp nhiều cây để tăng tính ổn định.
* XGBoost sử dụng Gradient Boosting để sửa dần lỗi của các cây trước.

Random Forest và XGBoost được tối ưu riêng bằng Optuna. Mô hình cuối cùng được lựa chọn dựa trên kết quả thực nghiệm thay vì chọn trước theo cảm tính.

---

## 7. Tối ưu mô hình

Dự án sử dụng Optuna để tìm siêu tham số phù hợp cho:

### Random Forest

Một số siêu tham số được tối ưu:

* `n_estimators`
* `max_depth`
* `min_samples_split`
* `min_samples_leaf`
* `max_features`

### XGBoost

Một số siêu tham số được tối ưu:

* `n_estimators`
* `max_depth`
* `learning_rate`
* `min_child_weight`
* `subsample`
* `colsample_bytree`
* `reg_alpha`
* `reg_lambda`
* `gamma`

Cross-validation được sử dụng để giảm sự phụ thuộc vào một lần chia dữ liệu.

---

## 8. Các chỉ số đánh giá

Các mô hình được đánh giá bằng:

* Accuracy
* Precision
* Recall
* Specificity
* F1-score
* F2-score
* ROC-AUC
* PR-AUC
* Confusion Matrix
* False Positive
* False Negative

Trong bài toán y tế, Recall và F2-score được ưu tiên vì mục tiêu quan trọng là giảm số bệnh nhân thật sự có nguy cơ nhưng bị mô hình bỏ sót.

---

## 9. Probability Calibration và Threshold Tuning

Mô hình được hiệu chỉnh xác suất bằng Probability Calibration.

Sau đó, nhiều threshold được so sánh:

* Threshold mặc định `0.5`.
* Threshold cân bằng Recall và Specificity.
* Threshold sàng lọc với Recall tối thiểu.
* Threshold có ràng buộc về Specificity.

Threshold cuối cùng được chọn trên tập Validation. Tập Test chỉ được sử dụng ở bước đánh giá cuối cùng.

---

## 10. Giải thích mô hình bằng SHAP

SHAP được sử dụng để:

* Xác định các đặc trưng quan trọng trên toàn bộ dữ liệu.
* Giải thích đặc trưng nào làm tăng hoặc giảm nguy cơ dự đoán.
* Giải thích dự đoán cho từng bệnh nhân cụ thể bằng biểu đồ Waterfall.

SHAP chỉ giải thích cách mô hình sử dụng dữ liệu, không chứng minh quan hệ nhân quả y khoa.

---

## 11. Giao diện demo

Dự án có giao diện Gradio bằng tiếng Việt.

Người dùng có thể nhập:

* Tuổi
* Giới tính
* Chiều cao
* Cân nặng
* Huyết áp
* Cholesterol
* Glucose
* Tình trạng hút thuốc
* Uống rượu/bia
* Hoạt động thể chất

Giao diện trả về:

* Điểm nguy cơ đã được hiệu chỉnh của mô hình.
* Kết quả sàng lọc.
* BMI, hiệu áp và MAP.
* Bảng tham khảo một số chỉ số thông thường.
* Cảnh báo khi dữ liệu đầu vào không hợp lý hoặc nằm ngoài phạm vi huấn luyện.

---

## 12. Cấu trúc thư mục

```text
heart-disease-prediction/
│
├── heart_disease_prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── data/
    └── README.md
```

Dataset `cardio_train.csv` không được commit lên GitHub và cần tải riêng.

---

## 13. Hướng dẫn chạy trên Google Colab

### Bước 1: Tải repository

Có thể tải repository dưới dạng ZIP hoặc clone bằng Git:

```bash
git clone https://github.com/[TEN_TAI_KHOAN]/heart-disease-prediction.git
```

### Bước 2: Mở notebook

Mở file:

```text
heart_disease_prediction.ipynb
```

bằng Google Colab.

### Bước 3: Tải dataset

Tải file `cardio_train.csv` theo hướng dẫn trong:

```text
data/README.md
```

### Bước 4: Chạy notebook

Chạy lần lượt các cell từ trên xuống dưới.

Khi notebook yêu cầu tải dữ liệu, chọn file:

```text
cardio_train.csv
```

### Bước 5: Chạy Optuna

Để kiểm tra nhanh, có thể đặt số trial từ 10 đến 20.

Đối với kết quả cuối, nên chạy từ 30 đến 50 trial cho mỗi mô hình.

### Bước 6: Chạy giao diện demo

Chạy cell Gradio ở cuối notebook.

Colab sẽ tạo một đường dẫn dạng:

```text
https://xxxxx.gradio.live
```

Mở đường dẫn để sử dụng giao diện dự đoán.

---

## 14. Cài đặt thư viện

Các thư viện chính:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
optuna
shap
gradio
joblib
scipy
```

Có thể cài bằng:

```bash
pip install -r requirements.txt
```

---

## 15. Hạn chế của mô hình

* Dataset chỉ phản ánh nhóm đối tượng có trong dữ liệu huấn luyện.
* Một số chỉ số như hút thuốc, uống rượu và vận động có thể là dữ liệu tự khai báo.
* Mô hình không sử dụng đầy đủ hồ sơ bệnh án, tiền sử gia đình hoặc kết quả xét nghiệm chuyên sâu.
* Điểm nguy cơ của mô hình không phải xác suất mắc bệnh thực tế tuyệt đối.
* Mô hình không thay thế bác sĩ hoặc quy trình chẩn đoán y tế.
* Dự đoán có thể kém tin cậy khi dữ liệu đầu vào nằm ngoài phạm vi huấn luyện.

---

## 16. Kết luận

Dự án xây dựng một quy trình học máy tương đối đầy đủ từ kiểm tra dữ liệu, tiền xử lý, EDA, huấn luyện, tối ưu mô hình, hiệu chỉnh xác suất, lựa chọn threshold, giải thích bằng SHAP đến triển khai giao diện demo.

Điểm trọng tâm của dự án là so sánh công bằng Random Forest và XGBoost sau khi tối ưu bằng Optuna, đồng thời lựa chọn threshold phù hợp với mục tiêu sàng lọc y tế.

---

## 17. Thành viên thực hiện

* Họ và tên: `Nguyễn Xuân Sáng`
* Môn học: `Machine learning`