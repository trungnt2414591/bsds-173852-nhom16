
# Ước lượng tỷ lệ mắc bệnh đái tháo đường dựa trên HbA1c

## Thông tin dự án

- Nhóm thực hiện: Nhóm 16.
- Lớp: BSDS-173852.
- Lĩnh vực: Thống kê y sinh.
- Nguồn dữ liệu đề xuất: NHANES 2017–2018.

## Giới thiệu

Dự án sử dụng dữ liệu xét nghiệm HbA1c nhằm ước lượng tỷ lệ người trưởng thành đạt ngưỡng đái tháo đường, đánh giá độ bất định và phân tích sự khác biệt giữa các nhóm đối tượng.

## Mục tiêu

- Làm sạch và chuẩn hóa dữ liệu.
- Phân loại đối tượng theo HbA1c.
- Ước lượng tỷ lệ và khoảng tin cậy 95%.
- Phân tích theo tuổi và giới tính.
- Đảm bảo khả năng tái lập nghiên cứu.

## Cấu trúc repository

- docs/: Tài liệu thiết kế nghiên cứu.
- data/: Dữ liệu và từ điển dữ liệu.
- notebooks/: Mã phân tích thống kê.
- prompts/: Nhật ký sử dụng AI.
- claims/: Sổ đăng ký tuyên bố khoa học.
- reports/: Báo cáo và slide thuyết trình.
- releases/: Các phiên bản chính thức.

## Phương pháp nghiên cứu

Nghiên cứu cắt ngang sử dụng dữ liệu thứ cấp.

Định nghĩa kết cục chính:

HbA1c ≥ 6,5%.

Tỷ lệ được ước lượng có xét đến trọng số và thiết kế khảo sát NHANES.

## Hướng dẫn thực hiện

1. Sao chép repository.
2. Cài đặt môi trường phân tích.
3. Tải dữ liệu từ nguồn CDC.
4. Thực thi các notebook theo thứ tự.
5. Kiểm tra bảng số liệu và biểu đồ đầu ra.

## Nguồn dữ liệu

CDC/NCHS – National Health and Nutrition Examination Survey.

https://wwwn.cdc.gov/nchs/nhanes/

## Đạo đức nghiên cứu

Dự án sử dụng dữ liệu công khai phục vụ mục đích học tập và nghiên cứu.

Kết quả không thay thế chẩn đoán lâm sàng.

## Trạng thái dự án

Đang hoàn thiện tài liệu thiết kế, dữ liệu và quy trình phân tích.
