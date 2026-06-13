# HƯỚNG DẪN TẢI VÀ SỬ DỤNG DATASET

## 1. Dataset sử dụng

Dự án sử dụng bộ dữ liệu:

**Cardiovascular Disease Dataset**

Nguồn tham khảo:

```text
https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset
```

File được sử dụng trong notebook:

```text
cardio_train.csv
```

---

## 2. Vì sao dataset không được lưu trực tiếp trong repository?

Dataset không được commit trực tiếp lên GitHub nhằm:

* Giảm dung lượng repository.
* Tránh lưu trùng dữ liệu công khai.
* Giữ repository gọn và dễ quản lý.
* Tách biệt mã nguồn với dữ liệu đầu vào.
* Tuân thủ yêu cầu sử dụng và phân phối của nguồn dữ liệu.

File `.gitignore` đã được cấu hình để bỏ qua:

```text
cardio_train.csv
data/*.csv
```

---

## 3. Cách tải dataset

### Bước 1

Truy cập trang dataset trên Kaggle:

```text
https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset
```

### Bước 2

Đăng nhập tài khoản Kaggle.

### Bước 3

Bấm nút:

```text
Download
```

### Bước 4

Giải nén file vừa tải.

Bên trong sẽ có file:

```text
cardio_train.csv
```

---

## 4. Cách sử dụng trên Google Colab

Khi notebook chạy đến phần tải dữ liệu, Colab sẽ yêu cầu chọn file từ máy tính.

Chọn:

```text
cardio_train.csv
```

Notebook hỗ trợ đọc file có dấu phân cách `;`.

Ví dụ:

```python
import pandas as pd

df = pd.read_csv("cardio_train.csv", sep=";")
```

---

## 5. Cách đặt dữ liệu khi chạy trên máy tính

Có thể đặt file vào thư mục `data`:

```text
heart-disease-prediction/
│
├── heart_disease_prediction.ipynb
│
└── data/
    ├── README.md
    └── cardio_train.csv
```

Khi đó đọc dữ liệu bằng:

```python
import pandas as pd

df = pd.read_csv(
    "data/cardio_train.csv",
    sep=";"
)
```

Không commit file `cardio_train.csv` lên GitHub vì file đã được thêm vào `.gitignore`.

---

## 6. Thông tin các thuộc tính

| Thuộc tính    | Ý nghĩa                               | Kiểu dữ liệu |
| ------------- | ------------------------------------- | ------------ |
| `id`          | Mã định danh bản ghi                  | Số nguyên    |
| `age`         | Tuổi tính theo ngày                   | Số nguyên    |
| `gender`      | 1 = nữ, 2 = nam                       | Phân loại    |
| `height`      | Chiều cao, cm                         | Số nguyên    |
| `weight`      | Cân nặng, kg                          | Số thực      |
| `ap_hi`       | Huyết áp tâm thu                      | Số nguyên    |
| `ap_lo`       | Huyết áp tâm trương                   | Số nguyên    |
| `cholesterol` | 1 = bình thường, 2 = cao, 3 = rất cao | Thứ bậc      |
| `gluc`        | 1 = bình thường, 2 = cao, 3 = rất cao | Thứ bậc      |
| `smoke`       | 0 = không, 1 = có                     | Nhị phân     |
| `alco`        | 0 = không, 1 = có                     | Nhị phân     |
| `active`      | 0 = không, 1 = có                     | Nhị phân     |
| `cardio`      | 0 = không bệnh, 1 = có bệnh           | Target       |

---

## 7. Kiểm tra file sau khi tải

Sau khi đọc dữ liệu, có thể kiểm tra:

```python
print(df.shape)
print(df.columns.tolist())
df.head()
```

Kết quả mong đợi:

```text
Khoảng 70.000 dòng
13 cột
```

Danh sách cột:

```text
id
age
gender
height
weight
ap_hi
ap_lo
cholesterol
gluc
smoke
alco
active
cardio
```

---

## 8. Lưu ý về chất lượng dữ liệu

Dataset không có nhiều missing value dạng `NaN`, nhưng vẫn có thể tồn tại:

* Huyết áp âm.
* Huyết áp quá cao.
* Huyết áp tâm thu nhỏ hơn huyết áp tâm trương.
* Chiều cao quá thấp hoặc quá cao.
* Cân nặng không hợp lý.
* BMI bất thường.
* Dữ liệu trùng lặp sau khi loại bỏ cột `id`.

Các vấn đề trên được kiểm tra và xử lý trong notebook trước khi EDA và huấn luyện mô hình.

---

## 9. Lưu ý sử dụng

Dataset chỉ được sử dụng trong dự án với mục đích học tập và nghiên cứu học máy.

Kết quả từ mô hình không được sử dụng thay thế cho:

* Chẩn đoán y khoa.
* Tư vấn của bác sĩ.
* Xét nghiệm chuyên môn.
* Quyết định điều trị.
