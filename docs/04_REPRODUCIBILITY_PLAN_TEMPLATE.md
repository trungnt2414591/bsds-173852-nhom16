
# 04. Kế hoạch tái lập

| Nội dung | Thông tin |
|---|---|
| Chuẩn đầu ra | CLO6 |
| Mục tiêu | Đảm bảo nghiên cứu có thể chạy lại từ dữ liệu gốc |

## Quản lý

**Quy ước nhánh và commit**

- main: lưu phiên bản ổn định của dự án.
- feature/data: xử lý dữ liệu.
- feature/analysis: phân tích thống kê.
- feature/report: hoàn thiện báo cáo.

Thông điệp commit cần mô tả rõ nội dung thay đổi.

Ví dụ:

- docs: update clinical question
- data: add NHANES data dictionary
- analysis: calculate diabetes prevalence
- fix: correct missing data handling

**Môi trường**

Python 3.12, Jupyter, pandas, numpy, scipy, statsmodels, matplotlib. Phiên bản thư viện trực tiếp ghi tại requirements.txt; lưu `pip freeze` sau khi chạy thành công trên môi trường sạch. Thay thế phương án R ban đầu để tương thích run.py. Cần đối chiếu ước lượng Taylor với R survey trước khi nộp.

**Từ điển dữ liệu**

Lưu tại:

data/data_dictionary.csv

Từ điển bao gồm tên biến, mô tả, đơn vị, kiểu dữ liệu, mã phân loại và nguồn dữ liệu.

Thành viên phụ trách dữ liệu cập nhật từ điển khi có thay đổi.

## Thực thi

**Trình tự chạy**

1. Tải dữ liệu NHANES từ CDC.
2. Đọc các tệp XPT.
3. Kiểm tra dữ liệu và ghép theo SEQN.
4. Làm sạch và xác định quần thể nghiên cứu.
5. Phân loại HbA1c.
6. Tính tỷ lệ và khoảng tin cậy.
7. Phân tích theo nhóm tuổi và giới tính.
8. Xuất bảng biểu và báo cáo.

Các tệp thực thi: data/scripts/01_download_data.py, data/scripts/02_clean_data.py, notebooks/01_cleaning.ipynb, 02_eda.ipynb, 03_inference.ipynb và src/hba_analysis.py. Từ thư mục gốc chạy `python run.py setup`, `python run.py data`, `python run.py analysis`. Kết quả tại reports/tables và reports/figures. Giữ thiết kế MEC đầy đủ để tính phương sai miền.

Không sử dụng đường dẫn tuyệt đối của máy cá nhân.

**Hạt giống ngẫu nhiên**

Sử dụng:

    np.random.default_rng(42)

Áp dụng khi thực hiện các phương pháp có thành phần ngẫu nhiên.

Phân tích tỷ lệ có trọng số thông thường không yêu cầu tạo số ngẫu nhiên.

**Kết quả chạy lại trên máy sạch**

Trạng thái: Chưa thực hiện kiểm thử độc lập.

Sau khi hoàn thiện mã phân tích, một thành viên không trực tiếp viết mã sẽ thực hiện:

- Sao chép repository.
- Khôi phục môi trường.
- Tải dữ liệu.
- Chạy lần lượt các notebook.
- So sánh số lượng bản ghi và kết quả thống kê.
- Ghi nhận lỗi và sai khác, nếu có.

Kết quả kiểm thử phải được lưu kèm ngày thực hiện và tên thành viên kiểm thử.

