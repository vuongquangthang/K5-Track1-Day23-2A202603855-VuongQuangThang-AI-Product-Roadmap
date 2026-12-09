# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Tạo bộ CV-job pairs ẩn danh/được phép dùng, quy trình HR duyệt và pilot AI trích xuất bằng chứng từ CV | Thử sắp xếp hồ sơ theo nhóm tiêu chí công việc và phát hiện thiếu giấy tờ, không tự loại | Chỉ cân nhắc tự động tác vụ hành chính như phát hiện hồ sơ trùng hoặc gợi ý lịch; không tự xếp hạng/từ chối |
| 2. Giả thuyết | Ta tin rằng tóm tắt có dẫn chứng cùng HR duyệt sẽ giảm thời gian đọc CV mà không chuyển quyền quyết định cho AI | Ta tin rằng sắp xếp tác vụ và báo thiếu giấy tờ giúp HR làm việc nhanh hơn nếu sai lệch giữa nhóm được kiểm soát | Ta tin rằng tự động hóa hành chính rủi ro thấp có thể giảm thao tác lặp lại mà không ảnh hưởng cơ hội ứng viên |
| 3. Chỉ số và ngưỡng | ≥ 95% trường trích xuất đúng trên 500 trường; 0 thông tin trọng yếu bịa trên 1.000 trường; 100% quyết định do HR duyệt | ≥ 97% chính xác trên 500 CV-job pairs; chênh lệch lỗi giữa các nhóm được phép kiểm tra ≤ 5 điểm phần trăm với ≥ 100 mẫu mỗi nhóm | ≥ 99% chính xác trên 1.000 tác vụ hành chính; 0 lỗi hành chính nghiêm trọng trên 3.000 lượt |
| 4. Mức tự động | Mức 0 sang Mức 1 chỉ cho tóm tắt và đối chiếu có dẫn chứng; HR duyệt mọi quyết định shortlist/từ chối | Mức 2 cho sắp xếp hành chính có giám sát; HR vẫn tự xem xét hồ sơ và quyết định tuyển chọn | Mức 3 chỉ cho tác vụ hành chính rủi ro thấp; tuyển chọn vẫn do người quyết định |
| 5. Cổng đánh giá | ≥ 95% trích xuất đúng trên n ≥ 500 trường, 0 thông tin trọng yếu bịa trên n ≥ 1.000; HR và phụ trách dữ liệu ký duyệt | ≥ 97% chính xác trên n ≥ 500 CV-job pairs, chênh lệch lỗi ≤ 5 điểm phần trăm trên ≥ 100 mẫu mỗi nhóm đủ điều kiện; không còn lỗi nghiêm trọng mở; HR và compliance duyệt | ≥ 99% chính xác trên n ≥ 1.000 lượt và 0 lỗi hành chính nghiêm trọng trên n ≥ 3.000; chủ sản phẩm, HR, compliance xác nhận |
| 6. Điều kiện cần | CV có quyền sử dụng và thời hạn lưu; bộ đánh giá; log/audit; HR duyệt mọi quyết định và có nút dừng | Cỡ mẫu đủ, kiểm toán công bằng được phép, quy trình khiếu nại và giám sát; người HR kiểm mẫu và override | Tác vụ nằm trong danh mục rủi ro thấp, rollback đã thử, kiểm tra quyền riêng tư; không có quyền tự động từ chối ứng viên |
| 7. Căn cứ kinh tế | Ước lượng NV3: giá trị 6.000 đồng/lượt; biên chi phí hỗ trợ 30% ở M0, 63% ở M1; chưa tính thời gian HR quyết định | Ước lượng NV3: biên hỗ trợ 83% ở M2; chỉ xem xét nếu thời gian tiết kiệm và chi phí đầy đủ được đo, biên toàn quy trình ≥ 60% | Chưa có CS9; chỉ làm nếu pilot xác nhận tiết kiệm thực và không làm tăng harm hoặc chi phí tuân thủ |
| 8. Điều kiện dừng | NẾU đến ngày 60 độ chính xác trích xuất < 95% trên 500 trường hoặc có thông tin trọng yếu bịa trong 1.000 trường THÌ dừng pilot với hồ sơ thật, quay về kiểm thử offline và sửa dữ liệu/mô hình | NẾU kiểm toán ngày 180 phát hiện chênh lệch lỗi > 5 điểm phần trăm hoặc lỗi nghiêm trọng chưa xử lý THÌ không bật Mức 2, giữ Mức 1 có HR kiểm tra | Không cam kết ngày; không triển khai tự động tác vụ nào nếu chưa đạt cổng chất lượng, quyền riêng tư và kiểm toán công bằng |

- Ngày giao của tầng Bây giờ: Ngày 90 kể từ khi bắt đầu pilot có kiểm soát
- Ngày ra quyết định của tầng Tiếp theo: Ngày 180 kể từ khi bắt đầu pilot; ngày lịch cụ thể chốt khi có ngày khởi động
