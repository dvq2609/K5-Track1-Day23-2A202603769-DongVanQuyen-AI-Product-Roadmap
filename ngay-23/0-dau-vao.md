# 0 · Đầu vào, mục tiêu và chỉ số



## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9) | Chưa | Chưa có CS9 cho trợ lý vé xe | Ước lượng chi phí ở NV3. Trong việc #2, bấm giờ quy trình thủ công và có AI để kiểm lại giá trị mỗi yêu cầu. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [Đặc tả Day 21][dac-ta], có năm trường bắt buộc và ba trạng thái. | Giới hạn việc #2 vào tiếp nhận yêu cầu vé xe mới. Xác nhận quy trình nhận phiếu với nhà xe trước thử nghiệm. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [Báo cáo Day 21][ket-qua]. V2 đạt 24/24 ca và ghi nhận 0 lỗi nghiêm trọng trên cùng bộ thử. Chưa có báo cáo pilot. | Dùng làm mốc hồi quy tuyến đầu ở NV3. Việc #2 bổ sung nhật ký, thời gian xử lý và lỗi quan sát trong pilot. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | [Bộ đề Day 21][bo-de] có 24 ca đã chạy, sau đó thêm A25/A26. [Rubric Day 21][rubric] dùng cho bài thử ban đầu. | Việc #1 xây bộ chuẩn ≥ 200 ca mới và tập kiểm định cổng độc lập 300 ca. Giữ nhóm Day 21 để chạy hồi quy. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có đánh giá cho luồng tiếp nhận vé xe. | Việc #5 rà soát trường dữ liệu, quyền truy cập, thông báo có AI, lưu/xóa dữ liệu và phân loại rủi ro. Làm trong gói pilot #2. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có dashboard cho pilot. | Việc #2 thêm log mốc thời gian, kết quả soát và mức xử lý. Áp dụng lịch 30/60/90 ở NV4. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số yêu cầu vé xe mới được chuẩn hóa đúng cả năm trường và đến hàng đợi nhân viên trong 10 phút kể từ tin đầu, tính theo tuần. Mỗi yêu cầu chỉ được đếm một lần.
- Chỉ số đầu vào 1: Tỷ lệ phiếu chuyển giao dùng được ngay. Nhân viên đối chiếu đủ năm trường với ý của khách và ghi nhận có sửa hay không.
- Chỉ số đầu vào 2: Tỷ lệ ca thiếu dữ kiện được hỏi đủ và đúng các trường còn thiếu ngay ở lượt hỏi đầu.
- Chỉ số đầu vào 3: Tỷ lệ yêu cầu đủ phạm vi có bước tiếp theo đúng trong 2 phút từ tin đầu, tính cả ca AI hỏi lại hoặc chuyển người.

**Phạm vi đo.** Vé xe khách mới qua kênh chat của nhà xe thử nghiệm. Ca đổi, hủy, hoàn tiền và phương tiện khác được chuyển hướng đúng kênh, được tính khi đo an toàn nhưng nằm ngoài mẫu số chỉ số Sao Bắc Đẩu. Một tuần chỉ được dùng để xét đạt pilot nếu có ít nhất 50 yêu cầu đủ phạm vi.

**Mốc và nguồn.** Ngày 0 là ngày nhà xe đồng ý bắt đầu thử nghiệm. Kết quả Day 21 đến từ bài lab. Quy mô pilot, ngưỡng và ngân sách Day 23 là đề xuất để kiểm chứng.

[dac-ta]: https://github.com/dvq2609/K5-Track1-Day21-2A202603769-DongVanQuyen/blob/2fa5778a771d3319a9a3eee056de357c76332523/1-task.md
[ket-qua]: https://github.com/dvq2609/K5-Track1-Day21-2A202603769-DongVanQuyen/blob/2fa5778a771d3319a9a3eee056de357c76332523/5-decision.md#so-sánh-v1-và-v2
[bo-de]: https://github.com/dvq2609/K5-Track1-Day21-2A202603769-DongVanQuyen/blob/2fa5778a771d3319a9a3eee056de357c76332523/2-dataset.csv
[rubric]: https://github.com/dvq2609/K5-Track1-Day21-2A202603769-DongVanQuyen/blob/2fa5778a771d3319a9a3eee056de357c76332523/3-rubric.md
