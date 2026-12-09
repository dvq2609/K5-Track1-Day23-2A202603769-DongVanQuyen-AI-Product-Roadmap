# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn cho QA và điều phối viên | Đo đúng dữ kiện, phát hiện xác nhận đặt chỗ sai | Ta tin rằng bộ ca tiếng Việt có đáp án và quy tắc chấm chung sẽ giúp QA và điều phối viên phân biệt ca đủ dữ kiện, ca cần hỏi lại và ca phải chuyển kênh. | Trước ngày 30, ≥ 200 ca mới có đáp án. Hai người chấm độc lập khớp ≥ 90% trên 50 ca soát chéo. |
| 2 | Thử luồng nhận yêu cầu có nhân viên duyệt cho hành khách của 1 nhà xe | Đưa nhiều phiếu đúng tới nhân viên trong 10 phút | Ta tin rằng trích năm trường và hỏi lại đúng dữ kiện còn thiếu sẽ giúp hành khách đưa yêu cầu dùng được vào hàng đợi trong 10 phút. | Đến ngày 90, đạt ≥ 40 phiếu đúng trong 10 phút mỗi tuần, trong 2 tuần liên tiếp có ≥ 50 yêu cầu đủ phạm vi mỗi tuần. |
| 3 | Tự chuyển phiếu READY đủ điều kiện vào hàng đợi theo tuyến và ca trực | Giảm thao tác duyệt và chuyển nhầm hàng đợi | Ta tin rằng quy tắc định tuyến theo danh mục của nhà xe sẽ giúp điều phối viên nhận đúng phiếu nhanh hơn và giữ tỷ lệ cần người duyệt ở mức khả thi. | Ngày 150, ≥ 97% trong 1.000 ca kiểm định đạt cả dữ kiện, bước tiếp theo và tuyến xử lý. Tỷ lệ cần duyệt ≤ 30% trên ≥ 200 yêu cầu đủ phạm vi chạy thử ở chế độ mô phỏng. |
| 4 | Thử giám sát theo cảnh báo cho trưởng ca | Giảm duyệt thủ công và vẫn phát hiện ngoại lệ | Ta tin rằng cảnh báo theo nhóm lỗi và công tắc về Mức 2 sẽ giúp trưởng ca tập trung vào ngoại lệ khi phạm vi thử ổn định. | Đến ngày 330, nếu được duyệt kiểm định, ≥ 98% ca đạt và 0 lỗi nghiêm trọng trên 3.000 ca mới. Tỷ lệ duyệt ≤ 10% trên ≥ 500 yêu cầu đủ phạm vi chạy mô phỏng. |
| 5 | Rà soát rủi ro và luồng dữ liệu với phụ trách vận hành | Hạn chế lộ dữ liệu và giữ quyền can thiệp của nhà xe | Ta tin rằng sơ đồ dữ liệu, quyền truy cập theo vai trò và quy tắc chuyển người sẽ giúp nhân viên xử lý đúng các yêu cầu ngoài phạm vi hoặc có dữ liệu nhạy cảm. | Trước ngày 60, 100% điểm thu thập, truy cập và lưu dữ liệu trong sơ đồ có người phụ trách. 0 vi phạm quyền truy cập hoặc chính sách lưu giữ trên 30 ca kiểm tra nội bộ. |
| 6 | Tạo nhiều phiên bản lời chào cho kênh chat | Giảm bỏ cuộc trước khi cung cấp dữ kiện | Ta tin rằng nếu hành khách nhận lời chào ngắn và biết cần chuẩn bị thông tin gì, nhiều người sẽ cung cấp dữ kiện ngay ở lượt đầu. | Ngày 150 chốt giữ hay bỏ giả thuyết dựa trên ≥ 100 yêu cầu có log. Chỉ cân nhắc thử nếu tỷ lệ bỏ cuộc ở bước mở đầu ≥ 20%. Nếu thử, mục tiêu là giảm ≥ 10 điểm phần trăm so với lời chào cố định. |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,5 | 2 | 0,4 | 0,2 | 0,1 | 3,86 | 1 | Tự làm | Tất cả thay đổi đều cần bộ đề. Đặc tả và 24 ca đã chạy đủ làm khung, nhưng sẵn sàng đánh giá 0,2 vì chưa có tập kiểm định độc lập. |
| 2 | 5 | 5 | 0,5 | 3 | 0,3 | 0,2 | 0,2 | 2,34 | 2 | Tự làm | Tác động 5 vì phiếu đúng và nhanh là giá trị chính. Dữ liệu 0,3 vì chưa có quyền dùng dữ liệu pilot. Cách bàn giao dựa vào hàng đợi và nhân viên của nhà xe. |
| 3 | 4 | 4 | 0,5 | 4 | 0,2 | 0,2 | 0,1 | 1,14 | 4 | Tự làm | Rủi ro bị nuốt 0,1 vì cần danh mục tuyến và ca trực riêng. Hoãn sang Tiếp theo để #2 đo lỗi chuyển phiếu và #5 chốt quyền truy cập trước. |
| 4 | 3 | 3 | 0,5 | 5 | 0,1 | 0,1 | 0,2 | 0,45 | 6 | Chờ | Công sức 5 vì phải thu đủ dữ liệu và có người trực theo cảnh báo. Xem lại ngày 150 sau quyết định Mức 2. |
| 5 | 5 | 4 | 0,5 | 3 | 0,2 | 0,1 | 0,05 | 1,87 | 3 | Tự làm | Làm trong gói #2 vì luồng pilot phải chốt quyền, xử lý ngoại lệ và cách xóa dữ liệu trước ngày 60. Kiểm soát bám quy trình riêng của nhà xe. |
| 6 | 3 | 2 | 0,5 | 2 | 0,2 | 0,2 | 0,9 | 0,50 | 5 | Không làm | Rủi ro bị nuốt 0,9 vì đây là tác vụ tạo văn bản phổ thông. Dùng một lời chào cố định trong pilot và dùng log của #2 để kiểm tra tín hiệu bỏ cuộc. |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Bộ đề có Độ phủ 5 và Tác động 5 vì cả pilot và mọi lần lên mức đều cần cùng cách phát hiện lỗi. Công sức 2 nhờ có sẵn đặc tả và bộ ca Day 21 để dựng khung chấm.

Thang ước lượng cho quý đầu. Độ phủ 5 là toàn bộ luồng pilot, 4 là phần lớn luồng, 3 là một nhóm hẹp. Tác động 5 tác động trực tiếp đến chỉ số chính hoặc khả năng chứng minh nó. Công sức 2 là khoảng một tuần người, 3 là vài tuần người, 4–5 cần tích hợp hoặc vận hành qua nhiều tuần. Tự tin 0,5 cho mọi việc vì chưa có số từ nhà xe thử nghiệm.
