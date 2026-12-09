# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đánh giá có ≥ 300 CV-job pairs được phép dùng; hai HR gán nhãn khớp ≥ 90% trên 100 cặp; 100% trường dữ liệu có mục đích và chủ sở hữu | Nếu chưa đạt thì chỉ làm dữ liệu/benchmark, chưa dùng CV thật trong pilot | TV3 phụ trách đo lường và đầu mối HR |
| Ngày 60 | ≥ 95% trường trích xuất đúng trên 500 trường; 0 thông tin trọng yếu bịa trên 1.000 trường; 100% quyết định có HR duyệt | Đạt thì tiếp tục Mức 1 có duyệt; không đạt thì dừng pilot hồ sơ thật và quay offline | Trưởng nhóm HR và chủ sản phẩm |
| Ngày 90 | Thời gian đọc CV giảm trung vị ≥ 20% trên ≥ 100 hồ sơ; không có quyết định tự động; mọi khiếu nại và override được ghi nhận | Tiếp tục, sửa hoặc dừng theo chất lượng và khiếu nại; chưa tự động xếp hạng/từ chối | Chủ sản phẩm, HR và compliance |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ CV-job pairs; so chính xác trích xuất và lỗi trọng yếu; không có lỗi trọng yếu mới trên 1.000 trường | Giữ phiên bản cũ, chạy song song và chỉ đổi sau khi HR/compliance duyệt | Chủ sản phẩm và trưởng HR |
| Giá mô hình thay đổi | Chi phí mỗi CV, thời gian HR tiết kiệm và biên đầy đủ; cảnh báo nếu biên đo thực tế < 60% | Tính lại phương án; giới hạn thử hoặc dừng nếu kinh tế không đạt | Chủ sản phẩm và tài chính |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So chất lượng trích xuất, quyền riêng tư, khả năng audit và chi phí; xác định chức năng nào đã có sẵn | Mua phần phổ thông nếu đạt yêu cầu; giữ hoặc bỏ phần riêng dựa trên bằng chứng | Chủ sản phẩm và HR |
| Quy định mới hoặc hạn tuân thủ | 100% chức năng và loại dữ liệu đang dùng được rà soát trước ngày hiệu lực; không để quá hạn | Tạm dừng xử lý dữ liệu/chức năng bị ảnh hưởng đến khi có đánh giá và phê duyệt | Đầu mối tuân thủ và chủ sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Công cụ lọc hồ sơ tái tạo thiên lệch, ứng viên bị loại mà không được HR xem xét, như rủi ro thể hiện trong iTutorGroup và vụ kiện Workday | Điều kiện dừng | Dòng 8 tầng Bây giờ; không tự động từ chối và dừng pilot thật nếu có lỗi trọng yếu chưa khắc phục |
| 2 | CV bị lộ hoặc sử dụng sai mục đích do chưa rõ quyền truy cập, căn cứ và thời hạn lưu | Việc tầng Bây giờ | NV1 việc 7 và dòng 6 tầng Bây giờ; kiểm kê dữ liệu, hạn chế quyền và xóa theo lịch |
| 3 | Bộ đánh giá không đại diện cho ứng viên và che khuất chênh lệch giữa nhóm | Việc tầng Bây giờ | NV1 việc 3 và 5; kiểm tra chất lượng/cỡ mẫu theo nhóm được phép và công khai giới hạn |
