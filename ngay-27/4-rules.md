# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (tỷ lệ giữ chân tuần 2) < 15%
- TRONG: 2 lứa tuần đăng ký liên tiếp (14 ngày)
- VÀ: mỗi lứa tuần có ≥ 200 tài khoản đăng ký mới
- THÌ: Đóng băng 70% ngân sách quảng cáo kéo người dùng mới ngay sáng thứ Hai và chuyển toàn bộ đội sản phẩm sang sửa luồng ghi âm – đọc biên bản 7 ngày đầu dựa trên phỏng vấn 10 người dùng vừa rời bỏ.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù lượng người dùng hoạt động, và cấm chạy khuyến mãi giảm giá gói 99.000đ khi sản phẩm chưa giữ được thói quen họp qua tuần 2.

## Luật 2 · L3
- NẾU: L3 (chi phí AI nhóm 10% trả tiền dùng nặng nhất quy đổi tháng) > 95.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm top 10% có ≥ 20 tài khoản trả tiền (tổng tệp trả tiền ≥ 200 tài khoản)
- THÌ: Áp trần dùng hợp lý (fair-use) 30 giờ ghi âm/tháng cho gói 99.000đ, định tuyến cuộc họp dài trên 60 phút sang mô hình tóm tắt chi phí thấp hơn và tách nhóm vượt trần sang gói Pro 199.000đ/tháng.
- KHÔNG THÌ: Không tăng giá đồng loạt gói 99.000đ với 90% khách dùng bình thường, và không giữ cam kết "không giới hạn" để lấy tiếng trong khi lỗ trực tiếp trên từng khách dùng nặng.

## Luật 3 · O2 ⏹
- NẾU: O2 (tổng chi phí AI phân bổ mỗi khách trả tiền, bao gồm cả nhóm miễn phí) > 39.000đ/tháng
- TRONG: 2 tuần liên tiếp (theo mức quy đổi tháng)
- VÀ: tổng tệp có ≥ 200 khách hàng đang trả tiền
- THÌ: Tắt mô hình LLM chi phí cao cho toàn bộ tài khoản miễn phí (chuyển sang mô hình nhẹ giảm ≥ 50% chi phí), hạ gói miễn phí từ 3 xuống 2 cuộc họp/tháng (tối đa 45 phút/cuộc), và hiển thị màn hình nâng cấp ngay sau biên bản thứ 2.
- KHÔNG THÌ: Không nới thêm hạn mức miễn phí để kéo lượt tải, và cấm giảm giá gói 99.000đ xuống thấp hơn để cố đẩy tỷ lệ chuyển đổi.

## Luật 4 · O3 ⏹
- NẾU: O3 (CAC quảng cáo cho mỗi khách trả tiền) > 426.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: tổng ngân sách quảng cáo thực chi ≥ 20.000.000đ (hoặc ≥ 40 khách trả tiền mới từ quảng cáo)
- THÌ: Tắt ngay toàn bộ nhóm quảng cáo có CAC thực tế > 426.000đ từ sáng thứ Hai, cắt ngân sách kênh kém hiệu quả nhất về 0đ và chỉ giữ lại nhóm quảng cáo có CAC ≤ 383.000đ.
- KHÔNG THÌ: Không bơm thêm tiền quảng cáo với kỳ vọng thuật toán phân phối tự tối ưu, và cấm gộp khách tự nhiên (organic) vào mẫu số để làm đẹp con số CAC.

## Luật 5 · G1 ⏹
- NẾU: G1 (tỷ lệ rời bỏ khách trả tiền hằng tháng) > 8,5%/tháng
- TRONG: 2 chu kỳ gia hạn tháng liên tiếp
- VÀ: có ≥ 100 khách trả tiền đến kỳ gia hạn mỗi tháng
- THÌ: Đóng băng toàn bộ kế hoạch làm tính năng mới trong 2 tuần, gọi điện phỏng vấn trực tiếp 15 khách vừa hủy gói trong 7 ngày qua để chốt và vá 2 nguyên nhân rời bỏ lớn nhất.
- KHÔNG THÌ: Không tung mã giảm giá 30–50% ở màn hình hủy gói để giữ chân giả tạo, và cấm tăng chi quảng cáo để bù lượng khách vừa rời bỏ.

## Guardrail

- Khi siết gói miễn phí hoặc đẩy màn hình nâng cấp để cải thiện O1 và kéo O2 xuống, tỷ lệ giữ chân tuần 2 (L1) của nhóm khách trả tiền mới không được tụt dưới 25% và tỷ lệ yêu cầu hoàn tiền trong 48 giờ không được vượt 3%; vượt ngưỡng này thì thay đổi paywall không tính là thắng và phải hoàn tác ngay.
- Khi hạ bậc mô hình AI để giảm chi phí L3 và O2, tỷ lệ biên bản bị người dùng bấm báo lỗi hoặc chỉnh sửa trên 30% nội dung không được vượt 10% tổng số biên bản xuất ra trong tuần; vượt mức này phải dừng ngay việc hạ bậc mô hình.
