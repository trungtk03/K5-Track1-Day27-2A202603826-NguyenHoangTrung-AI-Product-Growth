# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự cài app và tự thanh toán trực tiếp gói tháng 99.000đ qua cổng thanh toán hoặc cửa hàng ứng dụng (không có công ty ký hợp đồng hay bên trung gian chia doanh thu).
- Ai dùng: Chính người dùng cá nhân đó mở app Keeply hằng tuần để ghi âm cuộc họp và đọc biên bản AI; người trả tiền và người sử dụng hằng tuần là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì người dùng cá nhân tương tác, tạo tài khoản, ghi âm cuộc họp và thanh toán trực tiếp trên app Keeply; Keeply sở hữu trực tiếp dữ liệu hành vi, kênh liên lạc và thương hiệu trước mặt người dùng cuối.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ từng khách hàng cá nhân tự trả gói 99.000đ/tháng hôm nay, người mở app dùng hằng tuần chính là người trả tiền đó, và chúng tôi chạm trực tiếp người dùng cuối qua app Keeply mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Bảng dưới rà toàn bộ bộ chỉ số chuẩn cho sản phẩm AI B2C theo thực tế hệ thống của Keeply (trước khi mở Khối 2).

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt tuần đầu (D7 Activation) | Đo được hôm nay | Bảng sự kiện ứng dụng (app analytics): khớp tài khoản đăng ký mới với sự kiện hoàn tất và mở đọc biên bản họp thật ≥ 10 phút trong 7 ngày |
| Tỷ lệ giữ chân tuần 2 (W2 / D7 Retention) | Đo được hôm nay | Bảng sự kiện ứng dụng theo nhóm tuần đăng ký (cohort): tài khoản có biên bản thật ở tuần 2 chia tổng tài khoản đăng ký mới cùng tuần |
| Tỷ lệ giữ chân D30 (D30 Cohort Retention) | Chưa đo được, làm được trong 2 tuần | Cần thiết lập bảng cohort chuẩn trên công cụ phân tích và chờ đủ 30 ngày kể từ tuần ra mắt của từng lứa đăng ký mới |
| Nhịp dùng hằng tuần trên người dùng hoạt động (Weekly Meetings / WAU) | Đo được hôm nay | Cơ sở dữ liệu phiên ghi âm và bảng log xuất biên bản trong backend ứng dụng |
| Tỷ lệ dùng hết hạn mức miễn phí (3 cuộc họp/tháng) | Chưa đo được, làm được trong 2 tuần | Cần gắn thêm sự kiện đếm mốc cuộc họp thứ 3 và lượt hiển thị màn hình nâng cấp (paywall) cho tài khoản miễn phí |
| Tỷ lệ chuyển đổi miễn phí sang trả tiền (D30 Free-to-Paid) | Đo được hôm nay | Đối chiếu bảng đăng ký mới với log giao dịch thành công lần đầu trên cổng thanh toán / App Store / Google Play |
| Tỷ lệ rời bỏ khách trả tiền hằng tháng (Monthly Paid Churn) | Đo được hôm nay | Báo cáo gia hạn và hủy gói hằng tháng từ cổng thanh toán / RevenueCat (tính trên tập khách đến kỳ gia hạn) |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và hóa đơn nhà cung cấp mô hình (nhận giọng nói + LLM) ghép theo `user_id` trong log gọi API |
| Chi phí AI nhóm 10% người trả tiền dùng nặng nhất (P90) | Đo được hôm nay | Khối 1 (85.000đ/tháng) và bảng tổng hợp token / phút âm thanh theo từng `user_id` nhóm trả tiền, lọc top 10% |
| Tổng chi phí AI phân bổ trên mỗi khách trả tiền (gồm nhóm miễn phí) | Đo được hôm nay | Tổng hóa đơn API AI của cả nhóm trả tiền (28.000đ/người) và nhóm miễn phí (Khối 1: 2.500đ/người) chia cho số khách trả tiền trong kỳ |
| Chi phí thu hút mỗi khách trả tiền (Paid CAC) | Đo được hôm nay | Khối 1 (420.000đ) và tổng chi tiêu quảng cáo trên các kênh trả phí chia cho số khách trả tiền mới từ quảng cáo |
| Thời gian hoàn vốn CAC và tỷ số LTV / CAC | Chưa đo được, làm được trong 2 tuần | Có công thức từ Khối 1, nhưng để đo thực tế cần ghép tự động hóa đơn AI theo nhóm tài khoản với bảng churn thực tế theo cohort |
| Chất lượng biên bản cảm nhận thực tế và tỷ lệ giới thiệu truyền miệng ngoại tuyến | Chưa biết cách đo | Vì lý do bảo mật nội dung họp riêng tư nên không có nhãn đối chiếu chuẩn (ground truth) cho mọi biên bản thật, và khách cài qua lời giới thiệu miệng không mang mã giới thiệu (referral link) thì hệ thống quảng cáo không truy nguồn được |
