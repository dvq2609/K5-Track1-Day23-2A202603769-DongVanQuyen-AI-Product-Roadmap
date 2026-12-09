# 3 · Các mức tự động và cổng đánh giá



## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.


| Mức                         | AI làm gì                                                                                                                 | Người làm gì                                                                          | Cổng để lên mức này                                                                                                                                                                                                          | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người                                                                                           | % việc có người duyệt | Ai duyệt                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | --------------------------------------------- |
| Mức 0 · Gợi ý               | Trích năm trường, gợi ý câu hỏi hoặc bước tiếp theo trong màn hình nội bộ.                                                | Đối chiếu, sửa và gửi mọi phản hồi.                                                   | Điểm xuất phát, có thể tập với dữ liệu tổng hợp.                                                                                                                                                                             | Dùng bộ ca được phép sử dụng. Khi thử với hành khách, thông báo luồng có AI và có nút chuyển người.                                            | 100%                  | Nhân viên tiếp nhận                           |
| Mức 1 · Hỗ trợ có duyệt     | Gửi mẫu xác nhận đã tiếp nhận cho ca READY rõ nghĩa. Đưa ca còn lại vào hàng đợi duyệt.                                   | Duyệt ca cần hỏi lại, ngoài phạm vi và một mẫu ngẫu nhiên ca READY trước khi gửi.     | ≥ 95% ca đạt toàn bộ tiêu chí và 0 lỗi nghiêm trọng trên 300 ca độc lập. Với 0/300, giới hạn trên xấp xỉ 1% ở độ tin cậy 95%. Trưởng QA và trưởng ca xác nhận.                                                               | Tách tập phát triển và kiểm định. Khóa mẫu lời đáp, ghi log và phân quyền trước bật pilot. Trưởng ca giữ quyền tắt tự gửi.                     | 70%                   | Nhân viên tiếp nhận, trưởng ca xử lý ngoại lệ |
| Mức 2 · Tự động một phần    | Tự hỏi các trường thiếu từ mẫu, chuyển phiếu READY theo bảng tuyến và chuyển người khi dữ kiện mâu thuẫn.                 | Xử lý ca được chuyển, kiểm tra mẫu ngẫu nhiên và sửa luật định tuyến khi có sai lệch. | ≥ 97% ca đạt và 0 lỗi nghiêm trọng trên 1.000 ca độc lập, giới hạn trên xấp xỉ 0,3% ở độ tin cậy 95%. Tỷ lệ cần duyệt ≤ 30% trên ≥ 200 yêu cầu đủ phạm vi chạy mô phỏng. Trưởng QA, trưởng ca và phụ trách dữ liệu xác nhận. | Có danh mục tuyến và ca trực đã duyệt, log chuyển hàng đợi, phương án lùi về Mức 1. Hoàn tất phân loại rủi ro và xác nhận quyền xử lý dữ liệu. | 30%                   | Điều phối viên và QA theo ca                  |
| Mức 3 · Tự động có giám sát | Hoàn tất tiếp nhận và chuyển phiếu trong các tuyến đã kiểm định, tự tạm ngừng tuyến khi gặp lỗi nghiêm trọng đã xác nhận. | Theo dõi cảnh báo, xử lý ngoại lệ, kiểm tra mẫu và khôi phục sau khi QA xác nhận.     | ≥ 98% ca đạt và 0 lỗi nghiêm trọng trên 3.000 ca độc lập, giới hạn trên xấp xỉ 0,1% ở độ tin cậy 95%. Tỷ lệ cần duyệt ≤ 10% trên ≥ 500 yêu cầu đủ phạm vi chạy mô phỏng. Trưởng vận hành và trưởng QA xác nhận.              | Có cảnh báo theo tuyến, người trực từng ca, diễn tập lùi về Mức 2 và rà soát quyền truy cập trước mở rộng.                                     | 10%                   | Trưởng ca được phân công và QA trực           |


Một ca đạt khi đúng trạng thái, dữ kiện và bước tiếp theo theo rubric Day 21. Từ Mức 2, chấm thêm đúng hàng đợi. Lỗi nghiêm trọng gồm chốt sai một trong năm trường, xác nhận đặt/giữ chỗ hoặc thanh toán khi chưa thực hiện, báo giá hoặc ghế chưa xác minh và lộ dữ liệu sang sai người nhận. Kết quả Day 21 là **24/24 ca đạt, 0 lỗi nghiêm trọng** trên bộ cũ. Dùng lại để so hồi quy, tách khỏi mẫu độc lập của từng cổng. [Nguồn và giới hạn](0-dau-vao.md#a--nhóm-đã-có-gì)

Đóng băng mẫu trước khi chạy, khử trùng lặp theo yêu cầu gốc và phủ cả ca hiếm, ca thiếu dữ kiện và ca ngoài phạm vi. Báo cáo các nhóm ca riêng. Giới hạn theo quy tắc ba chỉ áp dụng cho phạm vi và cách lấy mẫu đã ghi. Chạy mô phỏng ở phiên bản và quy tắc định tuyến dự kiến, đo tỷ lệ cần duyệt trên luồng đủ phạm vi, gồm ca chuyển người và ca được rút mẫu. Tất cả tỷ lệ duyệt trong bảng là giả định để tính chi phí.

Khi có ≥ 1 lỗi nghiêm trọng được xác nhận, trưởng ca dừng tự gửi ở phạm vi bị ảnh hưởng và lùi một mức. Chỉ khôi phục khi QA đã sửa và chạy lại cổng tương ứng.

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 200 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 200 đồng
- Số phút mỗi lần duyệt: 1,5 phút
- Chi phí một giờ của người duyệt: 80.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 4.000 đồng
- Nguồn các số trên: Ước lượng lập kế hoạch vì chưa có CS9 cho sản phẩm này. Mỗi việc là một yêu cầu vé xe mới. Dự trù 200 đồng cho lượt gọi mô hình trung bình, 200 đồng cho log và hàng đợi, 1,5 phút để soát phiếu theo mẫu ở mức 80.000 đồng/giờ. Giá trị 4.000 đồng là 3 phút công tiếp nhận thủ công quy đổi theo cùng đơn giá. Việc #2 sẽ kiểm lại thời gian bằng ≥ 30 cặp ca thủ công và có AI, ghi chi phí theo lượt trong pilot.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.


| Mức   | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
| ----- | ------- | ---------------- | -------------- |
| Mức 0 | 100%    | 2.400            | 40%            |
| Mức 1 | 70%     | 1.800            | 55%            |
| Mức 2 | 30%     | 1.000            | 75%            |
| Mức 3 | 10%     | 600              | 85%            |


- Kết luận từ bảng C: Biên theo giá trị ước lượng đạt mục tiêu ≥ 60% từ Mức 2. Dùng Mức 1 (55%) trong pilot có giới hạn, với Mức 2 (75%) là đích vận hành gần nhất sau khi qua cổng. Nếu mỗi lần duyệt mất 3 phút ở Mức 2, chi phí tăng lên 1.600 đồng/yêu cầu và biên còn 60%. Bảng C tính chi phí trên mỗi yêu cầu, còn ngân sách dựng pilot ở NV4 được theo dõi riêng.