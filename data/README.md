
# DỮ LIỆU NGHIÊN CỨU

## 1. Giới thiệu

Đề tài: Ước lượng tỷ lệ đái tháo đường dựa trên chỉ số HbA1c.

Nhóm thực hiện: Nhóm 16.

Dữ liệu nghiên cứu được sử dụng để thực hiện thống kê mô tả, ước lượng tỷ lệ người có HbA1c đạt ngưỡng đái tháo đường và xây dựng khoảng tin cậy 95%.

## 2. Nguồn dữ liệu

- National Health and Nutrition Examination Survey (NHANES).
- Đơn vị cung cấp: CDC/NCHS, Hoa Kỳ.
- Giai đoạn dữ liệu dự kiến: 2017–2018.
- Nguồn: https://wwwn.cdc.gov/nchs/nhanes/

Hai bộ dữ liệu chính:

- GHB_J: Dữ liệu xét nghiệm HbA1c.
- DEMO_J: Dữ liệu nhân khẩu học.

## 3. Cấu trúc thư mục

- raw/: Lưu dữ liệu thô, không đưa lên GitHub.
- scripts/: Chứa mã nguồn tải và làm sạch dữ liệu.
- processed/: Chứa dữ liệu đã xử lý.
- data_dictionary.csv: Mô tả các biến nghiên cứu.
- manifest.yml: Thông tin nguồn và điều kiện sử dụng dữ liệu.

## 4. Các biến nghiên cứu

- SEQN: Mã đối tượng khảo sát.
- RIDAGEYR: Tuổi.
- RIAGENDR: Giới tính.
- LBXGH: Chỉ số HbA1c (%).
- WTMEC2YR: Trọng số khảo sát.
- SDMVSTRA: Tầng lấy mẫu.
- SDMVPSU: Đơn vị lấy mẫu.
- Diabetes: Biến chỉ báo đạt ngưỡng HbA1c đái tháo đường.
- HbA1c_group: Nhóm phân loại HbA1c.

## 5. Quy trình xử lý dữ liệu

1. Tải dữ liệu từ NHANES.
2. Ghép dữ liệu xét nghiệm và nhân khẩu học thông qua SEQN.
3. Kiểm tra dữ liệu trùng lặp.
4. Loại bỏ bản ghi thiếu thông tin cần thiết.
5. Lựa chọn đối tượng từ 18 tuổi trở lên.
6. Phân loại đối tượng theo chỉ số HbA1c.
7. Xuất dữ liệu sạch phục vụ phân tích thống kê.

## 6. Phân loại HbA1c

- Bình thường: HbA1c < 5,7%.
- Tiền đái tháo đường: 5,7% <= HbA1c < 6,5%.
- Ngưỡng đái tháo đường: HbA1c >= 6,5%.

## 7. Hướng dẫn thực thi

Chạy lần lượt các lệnh từ thư mục gốc của repository:

    pip install pandas numpy requests
    python data/scripts/01_download_data.py
    python data/scripts/02_clean_data.py

Dữ liệu sau xử lý được lưu tại:
data/processed/nhanes_cleaned.csv

## 8. Đạo đức và giới hạn nghiên cứu

Nghiên cứu sử dụng dữ liệu thứ cấp được công bố công khai. Không thu thập hoặc tái nhận diện thông tin cá nhân.

Kết quả phục vụ mục đích nghiên cứu thống kê, không thay thế chẩn đoán lâm sàng và không mặc nhiên đại diện cho dân số Việt Nam.
