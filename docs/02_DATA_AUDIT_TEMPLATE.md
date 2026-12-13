
# 02. Kiểm toán dữ liệu

| Nội dung | Thông tin |
|---|---|
| Chuẩn đầu ra | CLO2 |
| Nguồn dữ liệu | CDC/NCHS – NHANES 2017–2018 |
| Loại dữ liệu | Dữ liệu thứ cấp công khai |

## Danh mục và nguồn gốc

**Danh mục dữ liệu**

| Tệp | Nội dung | Định dạng |
|---|---|---|
| GHB_J.xpt | Kết quả xét nghiệm HbA1c | XPT |
| DEMO_J.xpt | Thông tin nhân khẩu học và thiết kế khảo sát | XPT |
| DIQ_J.xpt | Thông tin tiền sử đái tháo đường, nếu sử dụng | XPT |

Tệp GHB_J có 6.401 bản ghi và 2 biến chính, dung lượng khoảng 101,1 KB.

Tệp DEMO_J có dung lượng khoảng 3,3 MB.

**Nguồn gốc**

Dữ liệu được thu thập trong chương trình National Health and Nutrition Examination Survey (NHANES), do CDC/NCHS Hoa Kỳ thực hiện.

Chu kỳ đề xuất: 2017–2018.

Nguồn:

- https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/GHB_J.htm
- https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm

**Giấy phép và quyền phân phối lại**

Sử dụng bộ dữ liệu công khai theo điều kiện của CDC/NCHS. Không tìm cách nhận diện người tham gia. Ghi nhận nguồn và điều kiện sử dụng trong data/manifest.yml.

**Tình trạng ẩn danh**

Dữ liệu công khai không chứa tên hoặc địa chỉ trực tiếp của người tham gia. Biến SEQN là mã liên kết bản ghi giữa các tệp.

Không thực hiện tái định danh.

## FAIR

**Findable**

Dữ liệu được định danh bằng tên bộ khảo sát, chu kỳ và mã tệp.

**Accessible**

Có thể truy cập và tải từ trang chính thức của CDC/NCHS.

**Interoperable**

Dữ liệu gốc ở định dạng SAS Transport (XPT), có thể chuyển sang CSV bằng mã phân tích.

| Biến | Ý nghĩa | Đơn vị |
|---|---|---|
| SEQN | Mã người tham gia | Mã số |
| LBXGH | HbA1c | % |
| RIDAGEYR | Tuổi | Năm |
| RIAGENDR | Giới tính | Mã phân loại |
| RIDEXPRG | Tình trạng mang thai | Mã phân loại |
| WTMEC2YR | Trọng số khảo sát MEC | Số thực |
| SDMVSTRA | Tầng lấy mẫu | Mã số |
| SDMVPSU | Đơn vị lấy mẫu sơ cấp | Mã số |

**Reusable**

Lưu đường dẫn nguồn, từ điển dữ liệu, quy tắc xử lý và mã phân tích để người khác có thể tái lập nghiên cứu.

## Chất lượng

**Dữ liệu thiếu**

Theo tài liệu CDC, tệp GHB_J gồm:

| Trạng thái | Số bản ghi | Tỷ lệ |
|---|---:|---:|
| Có kết quả HbA1c | 6045 | 94,44% |
| Thiếu HbA1c | 356 | 5,56% |
| Tổng | 6401 | 100% |

Đây là thống kê của tệp gốc, chưa phải cỡ mẫu cuối cùng của nghiên cứu.

Cần đánh giá dữ liệu thiếu theo tuổi và giới tính. Chưa đủ căn cứ để kết luận cơ chế MCAR, MAR hay MNAR.

Không tự động thay giá trị HbA1c thiếu bằng giá trị trung bình.

**Ngoại lai và lỗi thiết bị**

Khoảng HbA1c ghi nhận trong tệp gốc: 3,8–16,2%.

Kiểm tra:

- Giá trị không hợp lệ.
- Bản ghi trùng lặp.
- Sai kiểu dữ liệu.
- Sai lệch khi ghép tệp.
- Giá trị bất thường so với tài liệu nguồn.

Không loại bỏ giá trị HbA1c cao chỉ vì là ngoại lai thống kê.

**Nhật ký làm sạch**

| Bước | Quy tắc | Số bản ghi ảnh hưởng |
|---|---|---|
| 1 | Đọc dữ liệu gốc | 6401 bản ghi GHB_J |
| 2 | Kiểm tra mã SEQN | Chờ thực thi |
| 3 | Ghép dữ liệu nhân khẩu học | Chờ thực thi |
| 4 | Giới hạn tuổi từ 20 trở lên | Chờ thực thi |
| 5 | Giữ thai kỳ trong mẫu chính; loại thai kỳ xác định ở phân tích độ nhạy | Chờ thực thi |
| 6 | Loại dữ liệu thiếu HbA1c | Chờ thực thi |
| 7 | Kiểm tra trọng số khảo sát | Chờ thực thi |
| 8 | Tạo biến phân loại HbA1c | Chờ thực thi |

Số bản ghi sau mỗi bước phải được xuất tự động từ mã phân tích.

## Bổ sung kiểm toán thực thi

Thêm BMX_J (BMI) và DIQ_J (tiền sử bệnh): https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.htm ; https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DIQ_J.htm . Script xuất inventory.csv (số dòng/cột, byte, SHA256, SEQN trùng), sample_flow.csv (từng bước lọc), missing_hba1c.csv (theo tuổi/giới), missing_variables.csv tại reports/tables/. GHB_J thiếu 356/6401 là mẫu số tệp gốc, không được đồng nhất với thiếu ở người trưởng thành sau ghép DEMO. Kết quả thực thi chưa có, không điền số chưa kiểm chứng.
