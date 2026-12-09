# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Trích xuất thông tin CV và chỉ ra vị trí bằng chứng; không chấm đạt/rớt | HR kiểm tra mọi bản tóm tắt; HR tự quyết định shortlist hoặc từ chối | Không cần: điểm xuất phát | Dữ liệu: CV có quyền sử dụng; hạ tầng: lưu trữ hạn chế quyền và log; tuân thủ: thông báo, mục đích và thời hạn lưu; con người: HR chịu trách nhiệm quyết định | 100% đầu ra AI được kiểm tra | Chuyên viên tuyển dụng |
| Mức 1 · Hỗ trợ có duyệt | So sánh bằng chứng CV với tiêu chí công việc đã công bố; nêu thiếu bằng chứng, không suy đoán đặc tính cá nhân | HR kiểm mẫu đầu ra và luôn duyệt mọi shortlist/từ chối; ứng viên có kênh hỏi lại | Độ chính xác trích xuất ≥ 95% trên ≥ 500 ca kiểm tra; 0 thông tin trọng yếu bịa trên n ≥ 1.000 trường; người xác nhận: HR và phụ trách dữ liệu | Dữ liệu: CV được phép và bộ đánh giá ẩn danh; hạ tầng: log, quyền truy cập, nút override; tuân thủ: đánh giá rủi ro và quy trình khiếu nại; con người: HR được huấn luyện về giới hạn AI | 50% | HR kiểm mẫu 50% bản tóm tắt; HR duyệt 100% mọi quyết định shortlist/từ chối |
| Mức 2 · Tự động một phần | Tự sắp xếp hồ sơ theo nhóm tiêu chí đã công bố và đánh dấu thiếu giấy tờ; không tự loại hồ sơ | HR kiểm mẫu, xem cả hồ sơ AI đánh dấu thấp và tự quyết định shortlist/từ chối | Độ chính xác ≥ 97% trên n ≥ 500 CV-job pairs; chênh lệch lỗi giữa các nhóm được phép kiểm tra ≤ 5 điểm phần trăm trên ≥ 100 mẫu mỗi nhóm; không còn lỗi nghiêm trọng chưa xử lý; người xác nhận: trưởng HR và compliance | Dữ liệu: bộ đánh giá đại diện, quyền sử dụng được duyệt; hạ tầng: audit log, giám sát sai lệch và khiếu nại; tuân thủ: đánh giá tác động; con người: HR kiểm mẫu và có quyền dừng | 20% | HR kiểm mẫu 20% đầu ra AI; HR duyệt 100% mọi quyết định shortlist/từ chối |
| Mức 3 · Tự động có giám sát | Chỉ tự động tác vụ hành chính rủi ro thấp như phát hiện hồ sơ trùng hoặc đề xuất lịch phỏng vấn; không xếp hạng hay từ chối ứng viên | HR theo dõi cảnh báo, kiểm mẫu và xử lý ngoại lệ; HR vẫn quyết định mọi bước tuyển chọn | 0 lỗi hành chính nghiêm trọng trên n ≥ 3.000 lượt; ≥ 99% chính xác trên n ≥ 1.000 lượt; kiểm toán công bằng và quyền riêng tư không còn phát hiện mức cao; người xác nhận: chủ sản phẩm, trưởng HR và compliance | Dữ liệu: danh mục tác vụ giới hạn; hạ tầng: cảnh báo, log và rollback đã thử; tuân thủ: tái đánh giá khi đổi mô hình; con người: người trực và quyền tắt tự động | 10% | HR kiểm mẫu 10% tác vụ hành chính; HR duyệt 100% mọi quyết định tuyển chọn |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 80 đồng
- Số phút mỗi lần duyệt: 2 phút
- Chi phí một giờ của người duyệt: 120.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 6.000 đồng
- Nguồn các số trên: Ước lượng minh họa, không có trong Day 22: 120 đồng mô hình và 80 đồng hạ tầng mỗi CV; kiểm mẫu 2 phút/lượt, chi phí giờ 120.000 đồng; giá trị 6.000 đồng giả định tiết kiệm 3 phút đọc ban đầu. Phép tính chỉ tính khâu hỗ trợ hành chính, chưa tính thời gian HR quyết định tuyển dụng; phải thay bằng CS9/đo thực tế trước khi ra quyết định.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 4.200 | 30% |
| Mức 1 | 50% | 2.200 | 63% |
| Mức 2 | 20% | 1.000 | 83% |
| Mức 3 | 10% | 600 | 90% |

- Kết luận từ bảng C: Với giá trị giả định 6.000 đồng/lượt, Mức 0 có biên 30% nên chỉ dùng ngắn trong pilot; Mức 1 trở lên đạt biên tính toán ≥ 60%. Đây chưa phải hiệu quả kinh tế của toàn quy trình vì chưa tính thời gian HR ra quyết định; không dùng biên ước lượng để tự động hóa tuyển chọn. Mọi quyết định shortlist/từ chối vẫn do HR đưa ra.
