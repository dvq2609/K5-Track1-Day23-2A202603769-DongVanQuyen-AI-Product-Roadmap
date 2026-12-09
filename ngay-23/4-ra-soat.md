# 4 · Lịch rà soát và khám nghiệm trước



## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | ≥ 200 ca có đáp án, đồng thuận ≥ 90% trên 50 ca chấm độc lập. | Chốt bộ đề khi đạt. Nếu thiếu, sửa hướng dẫn chấm và soát lại nhóm ca bất đồng. | Trưởng QA |
| Ngày 60 | ≥ 95% đạt và 0 lỗi nghiêm trọng trên 300 ca độc lập. 0 vi phạm kiểm soát dữ liệu trên 30 ca kiểm tra nội bộ. | Giao pilot, bật Mức 1 khi qua cổng và kiểm soát dữ liệu đạt. Khi kiểm soát dữ liệu chưa đạt chỉ chạy với dữ liệu tổng hợp. | Trưởng ca, trưởng QA và phụ trách dữ liệu |
| Ngày 90 | ≥ 40 phiếu đúng trong 10 phút mỗi tuần trong 2 tuần, mỗi tuần ≥ 50 yêu cầu đủ phạm vi. 0 lỗi nghiêm trọng, chi và cam kết chi ≤ 8 triệu đồng. | Nếu đạt, duy trì trong phạm vi pilot và chuẩn bị kiểm định Mức 2. Nếu thiếu phiếu hoặc thiếu mẫu, dừng mở rộng và sửa luồng. Nếu có lỗi nghiêm trọng, áp dụng đường lùi ngay khi xác nhận. | Phụ trách sản phẩm và trưởng ca |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Bản thay thế phải qua cổng của mức định chạy. Ưu tiên thử nếu tổng chi phí/yêu cầu giảm ≥ 10% mà vẫn đạt cổng. | Chạy song song trước khi đổi. Nếu bản cũ sắp ngừng và bản mới chưa qua cổng, trở về Mức 0 với người tiếp nhận. | Trưởng QA và phụ trách kỹ thuật |
| Giá mô hình thay đổi | Chi phí mỗi yêu cầu tăng ≥ 15% so với kỳ trước, hoặc chi phí Mức 2 vượt 40% giá trị/yêu cầu. | Tính lại biên và thử tối ưu lượt gọi. Giữ phạm vi hiện tại nếu chi phí vượt ngưỡng. | Phụ trách sản phẩm và vận hành |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Ứng viên phủ ≥ 80% chức năng trên 50 tình huống nghiệp vụ và ước tính rẻ hơn ≥ 20%. | Mở đánh giá phương án mua. Chỉ thay khi chạy qua cổng, tương thích hàng đợi và đáp ứng kiểm soát dữ liệu. | Phụ trách sản phẩm |
| Quy định mới hoặc hạn tuân thủ | ≥ 1 yêu cầu bắt buộc chưa có người phụ trách, hoặc còn ≤ 30 ngày đến hạn mà thiếu bằng chứng đáp ứng. | Tạm khóa phần xử lý chịu ảnh hưởng, gán người xử lý và cập nhật bằng chứng trước khi mở lại. | Phụ trách tuân thủ và trưởng vận hành |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI khẳng định đã giữ ghế, khiến hành khách bỏ qua bước đặt vé chính thức. | Điều kiện dừng | [Lộ trình, Bây giờ dòng 8](3-lo-trinh-ba-tang.md), ngắt tự gửi và lùi về Mức 0 khi xác nhận lỗi nghiêm trọng. |
| 2 | Nhân viên ca khác xem được phiếu chứa dữ liệu họ không cần xử lý. | Việc tầng Bây giờ | [Lộ trình, Bây giờ dòng 6](3-lo-trinh-ba-tang.md), phân quyền theo vai trò và kiểm tra quyền trước khi bật pilot. |
| 3 | Nền tảng bán vé bổ sung luồng nhận yêu cầu tương đương với chi phí thấp hơn. | Rủi ro theo dõi | Dòng đối thủ của bảng A và [lộ trình, Sau này dòng 6](3-lo-trinh-ba-tang.md), đánh giá mua khi đạt ngưỡng phủ và chi phí. |
