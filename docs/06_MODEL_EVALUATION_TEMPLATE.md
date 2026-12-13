
# 06. Đánh giá kết quả và mô hình

| Nội dung | Thông tin |
|---|---|
| Chuẩn đầu ra | CLO4, CLO5 |
| Phương pháp | Ước lượng tỷ lệ thống kê |

## Hiệu năng

**Chỉ số phù hợp**

Các chỉ số đánh giá chính:

- Tỷ lệ đạt ngưỡng đái tháo đường theo HbA1c.
- Tỷ lệ tiền đái tháo đường.
- Sai số chuẩn.
- Khoảng tin cậy 95%.
- Độ rộng khoảng tin cậy.
- Chênh lệch giữa tỷ lệ có trọng số và không trọng số.

Không áp dụng Accuracy, Precision, Recall, F1-score và AUC vì nghiên cứu không xây dựng mô hình phân loại dự báo.

Không tính độ nhạy và độ đặc hiệu nếu không có tiêu chuẩn tham chiếu độc lập.

**Bất định**

Mỗi tỷ lệ chính được trình bày kèm khoảng tin cậy 95%.

Độ chính xác được đánh giá thông qua:

    Margin of Error = (Upper CI - Lower CI) / 2

Khoảng tin cậy càng rộng thì mức độ bất định của ước lượng càng lớn.

Mục tiêu đề xuất là sai số biên không vượt quá 2 điểm phần trăm đối với tỷ lệ chung, nếu dữ liệu cho phép.

Kết quả định lượng sẽ được cập nhật sau khi thực thi notebook.

**Chẩn đoán giả định**

Kiểm tra:

- Tính hợp lệ của dữ liệu HbA1c.
- Số lượng đối tượng trong từng phân nhóm.
- Dữ liệu thiếu.
- Phân bố HbA1c.
- Trọng số khảo sát.
- Tính đầy đủ của biến tầng và cụm lấy mẫu.
- Độ ổn định của tỷ lệ khi thay đổi phương pháp phân tích.

Sử dụng biểu đồ histogram, boxplot và forest plot để trình bày kết quả.

Không yêu cầu HbA1c phải có phân phối chuẩn để tính tỷ lệ nhị phân.

## Rủi ro

**Hiệu chuẩn**

Không áp dụng - nghiên cứu không xây dựng mô hình dự báo xác suất.

**Hệ quả của sai lầm**

Dương tính giả:

Một người có HbA1c đạt ngưỡng nhưng chưa được xác nhận mắc bệnh bằng quy trình chẩn đoán phù hợp.

Hệ quả có thể bao gồm đánh giá quá cao nguy cơ bệnh hoặc gây lo lắng không cần thiết.

Âm tính giả:

Một người mắc đái tháo đường nhưng HbA1c dưới 6,5% do đang điều trị hoặc các yếu tố ảnh hưởng đến xét nghiệm.

Hệ quả là có thể đánh giá thấp tỷ lệ mắc bệnh thực tế.

Vì vậy, kết quả nghiên cứu cần được diễn giải theo đúng định nghĩa HbA1c đã lựa chọn.

**Giới hạn**

- Thiết kế cắt ngang không chứng minh quan hệ nhân quả.
- HbA1c có thể chịu ảnh hưởng của các yếu tố ngoài đường huyết.
- Dữ liệu thiếu có thể gây sai lệch chọn mẫu.
- Kết quả NHANES không đại diện trực tiếp cho người dân Việt Nam.
- Không thể phân biệt đái tháo đường type 1 và type 2 chỉ từ HbA1c.
- Một lần xét nghiệm không thay thế quy trình xác nhận chẩn đoán lâm sàng.

## Kết luận đánh giá

Phương pháp được xem là phù hợp khi quy trình phân tích có thể tái lập, tỷ lệ được tính đúng theo thiết kế khảo sát và độ bất định được trình bày đầy đủ.

Trạng thái: Chờ hoàn thiện kết quả phân tích thực tế.

## Đối chiếu kết quả nhóm đã báo cáo (chưa xác minh)

Slide 13: n=5.261, x=746, tỷ lệ thô 14,18%, tỷ lệ có trọng số 9,91%, KTC 95% 8,86-11,08%. Chênh lệch mô tả 4,27 điểm phần trăm. Slide 14-16: tỷ lệ theo tuổi/giới/BMI và kết hợp DIQ010. Đây là kết quả nhóm báo cáo, chưa phải đầu ra của mã mới. Sau khi chạy, lấy số liệu từ reports/tables/prevalence.csv và group_tests.csv, kiểm tra sai lệch và cập nhật slide/report. KTC logit không nhất thiết trùng phương pháp slide. Không suy ra chẩn đoán cá nhân hoặc nguyên nhân điều trị từ dữ liệu cắt ngang.

