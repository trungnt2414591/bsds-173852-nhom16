
# ƯỚC LƯỢNG TỶ LỆ MẮC BỆNH ĐÁI THÁO ĐƯỜNG DỰA TRÊN CHỈ SỐ HbA1c

**Nhóm thực hiện:** Nhóm 16

**Mã lớp:** BSDS-173852

**Đơn vị:** Đại học Bách khoa Hà Nội (HUST)

**Lĩnh vực:** Thống kê y sinh

---

## 1. Mục tiêu dự án (Objectives)

### 1.1. Bối cảnh

Đái tháo đường là bệnh rối loạn chuyển hóa mạn tính, có ảnh hưởng lớn đến sức khỏe cộng đồng và làm tăng nguy cơ mắc các biến chứng tim mạch, thận, thần kinh và mắt.

HbA1c là chỉ số phản ánh mức đường huyết trung bình trong khoảng 2–3 tháng, được sử dụng trong sàng lọc, chẩn đoán và theo dõi bệnh đái tháo đường.

Dự án ứng dụng kiến thức xác suất thống kê và phân tích dữ liệu y sinh nhằm ước lượng tỷ lệ người đạt ngưỡng đái tháo đường dựa trên chỉ số HbA1c.

### 1.2. Câu hỏi nghiên cứu

Tỷ lệ người trưởng thành có chỉ số HbA1c từ 6,5% trở lên trong quần thể nghiên cứu là bao nhiêu và khoảng tin cậy 95% của tỷ lệ này như thế nào?

### 1.3. Mục tiêu cụ thể

- Thu thập và chuẩn hóa dữ liệu xét nghiệm HbA1c.
- Xây dựng quy trình làm sạch dữ liệu.
- Phân loại đối tượng dựa trên ngưỡng HbA1c.
- Ước lượng tỷ lệ đạt ngưỡng đái tháo đường.
- Xác định sai số chuẩn và khoảng tin cậy 95%.
- Phân tích tỷ lệ theo nhóm tuổi và giới tính.
- Trực quan hóa kết quả bằng bảng và biểu đồ.
- Đảm bảo khả năng tái lập nghiên cứu.

---

## 2. Mô tả dữ liệu (Dataset Description)

### 2.1. Nguồn dữ liệu

Dự án lựa chọn bộ dữ liệu National Health and Nutrition Examination Survey (NHANES), chu kỳ 2017–2018, do CDC/NCHS Hoa Kỳ công bố.

Nguồn chính thức:

- https://wwwn.cdc.gov/nchs/nhanes/
- https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/GHB_J.htm
- https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm

### 2.2. Kích thước mẫu

Theo tài liệu mô tả dữ liệu GHB_J:

| Nội dung | Số lượng | Tỷ lệ |
|---|---:|---:|
| Tổng số bản ghi | 6401 | 100% |
| Có kết quả HbA1c | 6045 | 94,44% |
| Thiếu kết quả HbA1c | 356 | 5,56% |

Khoảng giá trị HbA1c trong dữ liệu gốc: 3,8–16,2%.

Cỡ mẫu phân tích cuối cùng được xác định sau khi ghép dữ liệu, loại bỏ bản ghi không hợp lệ và áp dụng tiêu chí lựa chọn người trưởng thành từ 20 tuổi trở lên.

### 2.3. Các biến chính

| Tên biến | Ý nghĩa | Kiểu dữ liệu |
|---|---|---|
| SEQN | Mã người tham gia | Định danh |
| LBXGH | Chỉ số HbA1c (%) | Định lượng |
| RIDAGEYR | Tuổi | Định lượng |
| RIAGENDR | Giới tính | Định tính |
| RIDEXPRG | Tình trạng mang thai | Định tính |
| WTMEC2YR | Trọng số khảo sát | Định lượng |
| SDMVSTRA | Tầng lấy mẫu | Định tính |
| SDMVPSU | Cụm lấy mẫu | Định tính |
| Diabetes_HbA1c | Phân loại theo ngưỡng đái tháo đường | Nhị phân |
| Age_group | Nhóm tuổi | Định tính |

### 2.4. Tiêu chuẩn phân loại HbA1c

| Chỉ số HbA1c | Phân loại |
|---|---|
| < 5,7% | Dưới ngưỡng tiền đái tháo đường |
| 5,7% đến dưới 6,5% | Ngưỡng tiền đái tháo đường |
| ≥ 6,5% | Ngưỡng đái tháo đường |

### 2.5. Bản quyền và điều kiện sử dụng

Dữ liệu NHANES được CDC/NCHS cung cấp dưới dạng dữ liệu công khai phục vụ nghiên cứu và phân tích thống kê.

Nhóm tuân thủ các điều kiện sử dụng của CDC/NCHS:

- Ghi rõ nguồn dữ liệu.
- Không thực hiện tái định danh người tham gia.
- Không sử dụng dữ liệu để xác định danh tính cá nhân.
- Trình bày kết quả dưới dạng thống kê tổng hợp.
- Tuân thủ các yêu cầu bảo mật và đạo đức nghiên cứu.

---

## 3. Quy trình làm việc (Workflow)

### 3.1. Sơ đồ quy trình

```mermaid
flowchart TD
    A[Thu thập dữ liệu NHANES] --> B[Kiểm toán dữ liệu]
    B --> C[Ghép dữ liệu theo SEQN]
    C --> D[Làm sạch dữ liệu]
    D --> E[Lựa chọn quần thể nghiên cứu]
    E --> F[Phân loại HbA1c]
    F --> G[Thống kê mô tả]
    G --> H[Ước lượng tỷ lệ]
    H --> I[Tính khoảng tin cậy 95%]
    I --> J[Phân tích theo tuổi và giới tính]
    J --> K[Trực quan hóa kết quả]
    K --> L[Đánh giá và viết báo cáo]
```

### 3.2. Các bước thực hiện

**Bước 1: Thu thập dữ liệu**

Tải dữ liệu HbA1c và dữ liệu nhân khẩu học từ NHANES.

**Bước 2: Tiền xử lý**

- Kiểm tra dữ liệu thiếu.
- Kiểm tra bản ghi trùng lặp.
- Ghép dữ liệu theo SEQN.
- Kiểm tra giá trị bất thường.
- Xác định quần thể nghiên cứu.

**Bước 3: Phân loại**

Tạo biến kết cục:

- Y = 1 nếu HbA1c ≥ 6,5%.
- Y = 0 nếu HbA1c < 6,5%.

**Bước 4: Phân tích thống kê**

- Tính tần số và tỷ lệ.
- Tính trung bình, trung vị và độ lệch chuẩn.
- Ước lượng tỷ lệ không trọng số.
- Ước lượng tỷ lệ có trọng số khảo sát.
- Xác định khoảng tin cậy 95%.

Công thức tỷ lệ không trọng số:

p = x / n

Trong đó:

- x: số người có HbA1c ≥ 6,5%.
- n: tổng số người đủ điều kiện phân tích.

Đối với ước lượng quần thể NHANES, sử dụng trọng số, tầng và cụm lấy mẫu để tính tỷ lệ và khoảng tin cậy phù hợp.

**Bước 5: Trực quan hóa**

- Histogram phân bố HbA1c.
- Biểu đồ tỷ lệ theo phân loại HbA1c.
- Biểu đồ tỷ lệ theo giới tính.
- Biểu đồ tỷ lệ theo nhóm tuổi.
- Biểu đồ khoảng tin cậy 95%.

**Bước 6: Đánh giá và báo cáo**

Đánh giá độ chính xác, sai lệch, giới hạn nghiên cứu và khả năng áp dụng kết quả.

### 3.3. Cấu trúc repository

| Thư mục | Nội dung |
|---|---|
| docs/ | Tài liệu thiết kế nghiên cứu 01–08 và khai báo AI |
| data/ | Dữ liệu gốc, dữ liệu sạch và từ điển dữ liệu |
| notebooks/ | Mã nguồn phân tích thống kê |
| prompts/ | Nhật ký sử dụng công cụ AI |
| claims/ | Tuyên bố khoa học và bằng chứng |
| reports/ | Báo cáo, slide và biểu đồ |
| releases/ | Các phiên bản phát hành |
| README.md | Hướng dẫn tổng quan dự án |

---

## 4. Hướng dẫn cài đặt và thực thi (Setup Instructions)

### 4.1. Môi trường đề xuất

- Ngôn ngữ: R 4.4.x.
- Phần mềm: RStudio.
- Định dạng notebook: R Markdown.
- Quản lý thư viện: renv.
- Quản lý mã nguồn: Git và GitHub.

### 4.2. Danh sách thư viện

| Thư viện | Chức năng |
|---|---|
| haven | Đọc dữ liệu XPT |
| dplyr | Xử lý dữ liệu |
| tidyr | Chuẩn hóa dữ liệu |
| ggplot2 | Trực quan hóa dữ liệu |
| survey | Phân tích khảo sát phức tạp |
| readr | Đọc và ghi dữ liệu CSV |
| knitr | Xuất tài liệu phân tích |
| rmarkdown | Thực thi R Markdown |
| renv | Quản lý phiên bản thư viện |

### 4.3. Sao chép repository

```bash
git clone https://github.com/trungnt2414591/bsds-173852-nhom16.git
cd bsds-173852-nhom16
```

### 4.4. Cài đặt thư viện

Mở RStudio tại thư mục gốc của dự án và chạy:

```r
install.packages(c(
  "haven",
  "dplyr",
  "tidyr",
  "ggplot2",
  "survey",
  "readr",
  "knitr",
  "rmarkdown",
  "renv"
))
```

Sau khi kiểm thử môi trường, lưu phiên bản thư viện bằng:

```r
renv::init()
renv::snapshot()
```

Khi chạy lại trên máy khác, sử dụng:

```r
install.packages("renv")
renv::restore()
```

### 4.5. Tải dữ liệu

Lệnh thực thi script tải dữ liệu dự kiến:

```bash
Rscript data/download_data.R
```

### 4.6. Chạy các notebook

Thực hiện lần lượt từ thư mục gốc của dự án:

```r
rmarkdown::render("notebooks/01_data_import.Rmd")
rmarkdown::render("notebooks/02_data_cleaning.Rmd")
rmarkdown::render("notebooks/03_descriptive_analysis.Rmd")
rmarkdown::render("notebooks/04_prevalence_estimation.Rmd")
rmarkdown::render("notebooks/05_sensitivity_analysis.Rmd")
```

### 4.7. Kết quả đầu ra dự kiến

- Dữ liệu đã làm sạch tại data/processed/.
- Bảng kết quả tại reports/tables/.
- Biểu đồ tại reports/figures/.
- Báo cáo tổng kết tại reports/.
- Tệp renv.lock lưu thông tin môi trường phân tích.

Trạng thái: Các lệnh và đường dẫn trên là kế hoạch triển khai, cần được kiểm thử sau khi hoàn thiện mã nguồn.

---

## 5. Giới hạn của nghiên cứu (Limitations)

### 5.1. Giới hạn về dữ liệu

- Dữ liệu NHANES đại diện cho quần thể khảo sát tại Hoa Kỳ, không đại diện trực tiếp cho người dân Việt Nam.
- Dữ liệu thiếu có thể gây sai lệch kết quả.
- Việc giới hạn độ tuổi và loại bỏ bản ghi thiếu có thể ảnh hưởng đến cỡ mẫu.
- Một số phân nhóm có thể có cỡ mẫu nhỏ.

### 5.2. Giới hạn về phương pháp thống kê

- Nghiên cứu cắt ngang không chứng minh được quan hệ nhân quả.
- Kết quả phụ thuộc vào tiêu chí lựa chọn và loại trừ.
- Việc không sử dụng đúng trọng số khảo sát có thể gây sai lệch khi suy rộng kết quả.
- Các nhóm có ít đối tượng có thể có khoảng tin cậy rộng.

### 5.3. Giới hạn của chỉ số HbA1c

HbA1c có thể chịu ảnh hưởng bởi:

- Thiếu máu.
- Biến thể hemoglobin.
- Thay đổi tuổi thọ hồng cầu.
- Một số bệnh lý mạn tính.
- Tình trạng điều trị đái tháo đường.

Người đã mắc đái tháo đường và đang kiểm soát đường huyết tốt có thể có HbA1c dưới 6,5%.

### 5.4. Giới hạn về ứng dụng lâm sàng

Kết quả phản ánh tỷ lệ người đạt ngưỡng HbA1c được xác định trong nghiên cứu, không đồng nhất hoàn toàn với tỷ lệ mắc đái tháo đường theo định nghĩa chẩn đoán đầy đủ.

Nghiên cứu phục vụ mục đích học tập và thống kê y sinh, không thay thế chẩn đoán, tư vấn hoặc quyết định điều trị của bác sĩ.

---

**Nhóm 16 – BSDS-173852**

**Đại học Bách khoa Hà Nội**
