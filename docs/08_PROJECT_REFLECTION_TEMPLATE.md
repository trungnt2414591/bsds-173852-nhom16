
# 08. Tổng kết và bài học

| Nội dung | Thông tin |
|---|---|
| Chuẩn đầu ra | CLO6, CLO7 |
| Nhóm | Nhóm 16 |
| Đề tài | Ước lượng tỷ lệ mắc bệnh đái tháo đường dựa trên HbA1c |

## Phản tư

**Khó khăn và cách vượt qua**

### Khó khăn về dữ liệu

Dữ liệu NHANES được tổ chức thành nhiều tệp khác nhau, vì vậy cần xác định đúng biến nghiên cứu và mã liên kết.

Giải pháp:

- Sử dụng SEQN để ghép dữ liệu.
- Đọc tài liệu Codebook.
- Xây dựng từ điển dữ liệu.
- Kiểm tra số lượng bản ghi trước và sau khi ghép.

### Khó khăn về phương pháp thống kê

Công thức ước lượng tỷ lệ thông thường giả định lấy mẫu ngẫu nhiên đơn, trong khi NHANES sử dụng thiết kế khảo sát phức tạp.

Giải pháp:

- Phân biệt tỷ lệ trong mẫu và tỷ lệ quần thể.
- Sử dụng trọng số khảo sát.
- Tính khoảng tin cậy có xét đến tầng và cụm lấy mẫu.

### Khó khăn về diễn giải lâm sàng

Ngưỡng HbA1c từ 6,5% trở lên không đồng nghĩa mọi trường hợp đều đã được xác nhận chẩn đoán đái tháo đường.

Giải pháp:

- Xác định rõ định nghĩa kết cục.
- Phân biệt tỷ lệ theo HbA1c và tỷ lệ mắc bệnh theo chẩn đoán đầy đủ.
- Trình bày giới hạn của nghiên cứu.

### Sai sót thực tế trong quá trình thực hiện

Nội dung này sẽ được cập nhật sau khi nhóm hoàn thành kiểm thử và phân tích dữ liệu.

Cần mô tả lỗi đã gặp, nguyên nhân, biện pháp sửa và kết quả sau khi sửa.

**Quyết định sẽ làm khác**

Nếu thực hiện lại dự án, nhóm sẽ:

- Xác định nguồn dữ liệu và tiêu chí lựa chọn ngay từ đầu.
- Hoàn thiện kế hoạch thống kê trước khi phân tích.
- Xây dựng từ điển dữ liệu song song với mã xử lý.
- Lưu lại lịch sử thay đổi và kết quả kiểm thử.
- Kiểm chứng tài liệu tham khảo trước khi đưa vào báo cáo.
- Không phụ thuộc hoàn toàn vào kết quả do AI hỗ trợ.

**Hướng phát triển**

- Mở rộng phân tích sang nhiều chu kỳ NHANES.
- So sánh tỷ lệ giữa các giai đoạn.
- Kết hợp HbA1c với glucose huyết tương lúc đói.
- Bổ sung tiền sử chẩn đoán và điều trị.
- Phân tích mối liên quan với BMI, tuổi và các yếu tố nguy cơ.
- Đánh giá khả năng áp dụng phương pháp đối với dữ liệu Việt Nam.

## Tổng kết

Dự án hướng đến vận dụng kiến thức xác suất thống kê vào bài toán y sinh thực tế.

Thông qua nghiên cứu, nhóm có thể củng cố kiến thức về:

- Tiền xử lý dữ liệu.
- Thống kê mô tả.
- Ước lượng tỷ lệ.
- Khoảng tin cậy.
- Thiết kế khảo sát.
- Trình bày và diễn giải kết quả.
- Khả năng tái lập nghiên cứu.
- Đạo đức và liêm chính khoa học.

## Phát hiện từ rà soát repository

Đã phát hiện mâu thuẫn mốc tuổi 18/20, phương án R so với notebook Python trống, định dạng manifest/claim/prompt không phù hợp công cụ kiểm tra và thiếu đường dẫn chứng cứ. Bản đề xuất sửa thống nhất ≥18, bổ sung mã Python, sửa cấu trúc file. Nhóm cần chạy trên dữ liệu CDC và kiểm tra chéo trước khi ghi nhận đã khắc phục thành công.

