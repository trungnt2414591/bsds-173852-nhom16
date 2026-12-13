
# 05. Kế hoạch phân tích thống kê

## 1. Thiết kế nghiên cứu

Nghiên cứu cắt ngang, sử dụng dữ liệu thứ cấp NHANES.

Đối tượng: Người trưởng thành từ 18 tuổi trở lên có kết quả HbA1c hợp lệ.

## 2. Mục tiêu phân tích

### Mục tiêu chính

Ước lượng tỷ lệ người có HbA1c từ 6,5% trở lên và khoảng tin cậy 95%.

### Mục tiêu phụ

- Ước lượng tỷ lệ tiền đái tháo đường theo HbA1c.
- Mô tả phân bố HbA1c.
- So sánh tỷ lệ giữa các nhóm tuổi và giới tính.
- Đánh giá ảnh hưởng của trọng số khảo sát.

## 3. Xác định biến

| Biến | Vai trò | Kiểu dữ liệu |
|---|---|---|
| HbA1c | Biến xét nghiệm | Định lượng liên tục |
| Diabetes_HbA1c | Biến kết cục | Nhị phân |
| Age | Biến phân nhóm | Định lượng |
| Age_group | Biến phân nhóm | Định tính |
| Gender | Biến phân nhóm | Định tính |
| WTMEC2YR | Trọng số | Định lượng |
| SDMVSTRA | Tầng lấy mẫu | Phân loại |
| SDMVPSU | Cụm lấy mẫu | Phân loại |

Quy ước:

- Diabetes_HbA1c = 1 nếu HbA1c ≥ 6,5%.
- Diabetes_HbA1c = 0 nếu HbA1c < 6,5%.

Nhóm tuổi:

- 18–39 tuổi.
- 40–59 tuổi.
- Từ 60 tuổi trở lên.

## 4. Xử lý dữ liệu

- Kiểm tra trùng lặp theo SEQN.
- Ghép dữ liệu xét nghiệm và nhân khẩu học.
- Kiểm tra giá trị thiếu.
- Áp dụng tiêu chí lựa chọn và loại trừ.
- Không thay thế HbA1c thiếu bằng giá trị trung bình.
- Không loại ngoại lai nếu chưa có căn cứ.
- Ghi lại số bản ghi sau mỗi bước.

## 5. Thống kê mô tả

Đối với biến định lượng:

- Trung bình.
- Độ lệch chuẩn.
- Trung vị.
- Khoảng tứ phân vị.
- Giá trị nhỏ nhất và lớn nhất.

Đối với biến định tính:

- Tần số.
- Tỷ lệ phần trăm.

## 6. Ước lượng tỷ lệ trong mẫu

Tỷ lệ không trọng số:

    p_hat = x / n

Trong đó:

- x: số đối tượng có HbA1c ≥ 6,5%.
- n: tổng số đối tượng hợp lệ.

Tỷ lệ phần trăm:

    P = (x / n) × 100%

Sai số chuẩn theo giả định lấy mẫu ngẫu nhiên đơn:

    SE = sqrt[p_hat × (1 - p_hat) / n]

Khoảng tin cậy Wald minh họa:

    CI95% = p_hat ± 1,96 × SE

Ưu tiên khoảng tin cậy Wilson khi mô tả tỷ lệ không trọng số.

Các công thức này không được sử dụng thay cho phương pháp khảo sát phức tạp khi suy rộng NHANES.

## 7. Ước lượng tỷ lệ có trọng số

Công thức:

    p_weighted = sum(w_i × y_i) / sum(w_i)

Trong đó:

- w_i: trọng số của đối tượng thứ i.
- y_i: biến phân loại HbA1c, nhận giá trị 0 hoặc 1.

Sử dụng:

- WTMEC2YR: trọng số khảo sát.
- SDMVSTRA: tầng lấy mẫu.
- SDMVPSU: cụm lấy mẫu.

Sử dụng Python, tuyến tính hóa Taylor theo tầng và PSU; giữ toàn bộ MEC trọng số dương, đánh dấu miền nghiên cứu.

Khoảng tin cậy 95% được tính bằng phương pháp phù hợp với thiết kế khảo sát phức tạp, có xét đến tầng, cụm và bậc tự do.

## 8. Phân tích so sánh

So sánh tỷ lệ theo:

- Nhóm tuổi.
- Giới tính.

Bản triển khai dùng kiểm định Wald thiết kế (không phải Rao-Scott), với tương phản tỷ lệ nhóm và hiệp phương sai Taylor; bỏ qua nếu ô quá ít ca/không ca (<10), ma trận suy biến hoặc bậc tự do không đủ.

Mức ý nghĩa thống kê: alpha = 0,05.

Các phân tích phụ có tính chất thăm dò và không được diễn giải như bằng chứng nhân quả.

## 9. Phân tích độ nhạy

- So sánh kết quả có trọng số và không trọng số.
- Đánh giá ảnh hưởng của dữ liệu thiếu.
- So sánh định nghĩa HbA1c đơn thuần với định nghĩa kết hợp tiền sử bệnh nếu có dữ liệu phù hợp.

## 10. Trình bày kết quả

Bảng kết quả chính:

| Phân nhóm | Cỡ mẫu | Số trường hợp | Tỷ lệ có trọng số | KTC 95% |
|---|---:|---:|---:|---|
| Toàn bộ | Chờ phân tích | Chờ phân tích | Chờ phân tích | Chờ phân tích |
| Nam | Chờ phân tích | Chờ phân tích | Chờ phân tích | Chờ phân tích |
| Nữ | Chờ phân tích | Chờ phân tích | Chờ phân tích | Chờ phân tích |
| 18-39 tuổi | Chờ phân tích | Chờ phân tích | Chờ phân tích | Chờ phân tích |
| 40-59 tuổi | Chờ phân tích | Chờ phân tích | Chờ phân tích | Chờ phân tích |
| ≥ 60 tuổi | Chờ phân tích | Chờ phân tích | Chờ phân tích | Chờ phân tích |

Biểu đồ:

- Histogram phân bố HbA1c.
- Biểu đồ tỷ lệ ba nhóm HbA1c.
- Biểu đồ tỷ lệ theo tuổi.
- Biểu đồ tỷ lệ theo giới tính.
- Forest plot trình bày tỷ lệ và KTC 95%.

## 11. Phần mềm

Python, Jupyter, pandas, numpy, scipy, statsmodels và matplotlib.

## 12. Nguyên tắc diễn giải

Kết quả phản ánh tỷ lệ đạt ngưỡng HbA1c trong quần thể nghiên cứu.

Không sử dụng kết quả như chẩn đoán xác định cho từng cá nhân hoặc kết luận về tỷ lệ đái tháo đường tại Việt Nam.

## 13. Bổ sung kế hoạch cỡ mẫu, độ nhạy và phương sai

- Với p kỳ vọng 0,10 (giả định lập kế hoạch), d = 0,02, alpha = 0,05: n = ceil(1,96² × 0,10 × 0,90 / 0,02²) = 865 theo lấy mẫu ngẫu nhiên đơn. DEFF giả định 2 và thiếu dữ liệu 10%: n = 1.921. Đây không phải cỡ mẫu thực tế NHANES. Tính DEFF và n hiệu dụng từ phương sai thực tế. Mục tiêu chính là độ chính xác, không kiểm định một tỷ lệ giả định.
- Kiểm định phụ: alpha 0,05, power mục tiêu 80%. Ví dụ thiết kế ngẫu nhiên đơn hai nhóm tỷ lệ 10% và 15%, phân bổ cân bằng, kiểm định hai phía, cần xấp xỉ 681 người mỗi nhóm; cần điều chỉnh theo DEFF và phân bổ thực tế. Không tuyên bố đạt power từ ví dụ này.
- BMI: BMXBMI, kg/m²; các mốc 18,5/23/25/30 nhằm tái lập slide nhóm, là phân nhóm mô tả, không áp dụng mốc 23 như chuẩn chung dân số Hoa Kỳ; nhóm cần xác nhận lý do lựa chọn. BMI thiếu không loại khỏi mẫu chính. DIQ010: 1 có, 2 không, 3 borderline (không tính đã chẩn đoán); 7/9/thiếu không xác định. So sánh HbA1c đơn thuần và kết hợp trên cùng miền có DIQ hợp lệ.
- Phương sai Taylor: với tỷ lệ p, tổng trọng số W trong miền, tuyến tính hóa z_i = w_i I(miền)(y_i-p)/W. Tổng z theo PSU, phương sai là tổng theo tầng của m/(m-1) × tổng bình phương độ lệch tổng PSU so với trung bình tầng. CI logit dùng phân phối t, df = số PSU có quan sát miền trừ số tầng có quan sát miền. Không báo CI logit nếu p=0/1 hoặc df không đủ. Tỷ lệ thô dùng Wilson, không dùng suy rộng quần thể.
- Phân tích độ nhạy: mốc 20/30 tuổi, loại thai kỳ xác định, kết cục kết hợp DIQ010; mẫu chính giữ thai kỳ, không gán thiếu thai kỳ là không mang thai. Đánh giá thiếu HbA1c theo tuổi/giới; chưa khẳng định cơ chế thiếu. Các kiểm định nhóm mang tính thăm dò, không suy luận nhân quả.
- Nguồn thiết kế: https://wwwn.cdc.gov/nchs/NHANES/tutorials/VarianceEstimation.aspx . Các bổ sung được thực hiện sau khi nhóm đã trình bày slide; ghi rõ là sửa đổi SAP, không giả định đã đăng ký trước.

