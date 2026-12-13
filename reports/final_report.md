# Báo cáo cuối 

## Tóm tắt
Nghiên cứu cắt ngang sử dụng NHANES 2017–2018 nhằm ước lượng tỷ lệ người trưởng thành ≥18 tuổi đạt HbA1c ≥6,5%, kèm KTC 95%. Nhóm đã báo cáo tỷ lệ có trọng số 9,91% trên slide; chưa được mã mới tái lập. Không coi đây là kết quả xác nhận.

## Đặt vấn đề
HbA1c phản ánh đường huyết trong khoảng 2-3 tháng; ngưỡng 6,5% hỗ trợ nhận diện tăng đường huyết. Nghiên cứu nhằm minh họa phương pháp ước lượng tỷ lệ quần thể với thiết kế khảo sát phức tạp.

## Phương pháp
Ghép DEMO_J, GHB_J, BMX_J và DIQ_J theo SEQN, giữ toàn bộ MEC trọng số dương, xác định miền chính ≥18 tuổi có HbA1c hợp lệ. Ước lượng tỷ số trọng số, phương sai Taylor theo SDMVSTRA/SDMVPSU, CI logit-t và Wilson cho tỷ lệ thô. Phân nhóm tuổi, giới, BMI; phân tích độ nhạy mốc tuổi, thai kỳ và tiền sử chẩn đoán. Xem SAP (docs/05_STATISTICAL_ANALYSIS_PLAN.md).

## Kết quả
Theo slide nhóm: 5.261 người, 746 đạt ngưỡng, tỷ lệ thô 14,18%, tỷ lệ có trọng số 9,91% (KTC 95% 8,86-11,08%). Các kết quả có trọng số chưa xác minh. Chạy pipeline để sinh reports/tables/prevalence.csv, sample_flow.csv, group_tests.csv và thay kết quả bằng đầu ra đã kiểm tra. Không sử dụng số liệu giả lập làm kết quả nghiên cứu.

## Bàn luận
Tỷ lệ thô và có trọng số khác nhau về đối tượng suy rộng; không thể kết luận quan hệ nhân quả từ phân nhóm. Một lần HbA1c không tương đương chẩn đoán xác nhận; người từng chẩn đoán có thể dưới ngưỡng. Dữ liệu thiếu, các nhóm ít ca và thiết kế cắt ngang giới hạn diễn giải. NHANES không đại diện cho Việt Nam. Không tái định danh cá nhân.

## Tài liệu tham khảo
- CDC NHANES GHB_J: https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/GHB_J.htm
- CDC Variance Estimation: https://wwwn.cdc.gov/nchs/NHANES/tutorials/VarianceEstimation.aspx
- Selvin et al. (2014): https://doi.org/10.7326/M13-2411
- Menke et al. (2015): https://doi.org/10.1001/jama.2015.10029
- Ho-Pham et al. (2017): https://doi.org/10.1371/journal.pone.0182192

Nhóm cần kiểm chứng nguồn và cập nhật kết quả chính thức trước khi nộp.

