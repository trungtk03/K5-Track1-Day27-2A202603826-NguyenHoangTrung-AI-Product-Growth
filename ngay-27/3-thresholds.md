# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Số cơ sở lấy từ **Khối 1 · Bài A (Keeply)**: giá gói tháng `99.000đ`, chi phí AI TB mỗi người trả tiền `28.000đ/tháng`, chi phí AI nhóm 10% trả tiền dùng nặng nhất `85.000đ/tháng`, chi phí AI mỗi người dùng miễn phí `2.500đ/tháng`, CAC quảng cáo `420.000đ/khách trả tiền`, mục tiêu công ty `LTV/CAC ≥ 3` và `hoàn vốn CAC ≤ 6 tháng`.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ giữ chân tuần 2 (W2 Retention) | ≥ 25% | 15% – < 25% | < 15% | NGÀNH: Mixpanel & Amplitude B2C Productivity D7/W2 Retention (trung vị 10–18%, top 25% đạt 20–28%) · kiểm tra 14/12/2026 | Nhịp dùng tự nhiên của Keeply là họp hằng tuần nên cần vượt nhóm top 25% (≥ 25%) để nuôi đường giữ chân phẳng, còn tụt dưới 15% báo hiệu thói quen gãy ngay tuần 2 và churn tháng sẽ vọt sau 4–6 tuần. |
| L2 | Tỷ lệ kích hoạt tuần đầu (D7 Activation) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ tuần từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Không có benchmark ngành khớp đúng hành động hoàn tất biên bản họp thật ≥ 10 phút trong 7 ngày và không suy ngược được từ Khối 1, nên chọn tự đo 2 tuần đầu thay vì đoán cảm tính. |
| L3 | Chi phí AI nhóm 10% trả tiền dùng nặng nhất (P90 quy đổi tháng) | ≤ 69.000đ/tháng | > 69.000đ – 95.000đ/tháng | > 95.000đ/tháng | TỰ TÍNH: xem phép tính L3 | Vượt 95.000đ/tháng sẽ kéo chi phí AI trung bình toàn tệp trả tiền vượt trần 29.000đ làm vỡ mục tiêu hoàn vốn 6 tháng và chạm sát điểm lỗ trực tiếp 99.000đ/khách, còn ≤ 69.000đ giữ biên lãi gộp tối thiểu 30% cho chính nhóm dùng nặng. |
| O1 | Tỷ lệ chuyển đổi miễn phí sang trả tiền trong 30 ngày (D30 Free-to-Paid) | ≥ 5,3% | 2,2% – < 5,3% | < 2,2% | NGÀNH: RevenueCat State of Subscription Apps (freemium D35 download-to-paid: trung vị 2,18%, P75 = 5,3%, P25 = 1,5%) · kiểm tra 14/12/2026 | Chuyển đổi dưới trung vị freemium 2,18% (đặt đỏ < 2,2%) khiến tỷ lệ người dùng miễn phí trên mỗi khách trả tiền phình to, làm chi phí AI nhóm miễn phí 2.500đ/người ăn mòn lãi gộp và đẩy CAC tăng vọt. |
| O2 | Tổng chi phí AI phân bổ trên mỗi khách trả tiền (gồm nhóm miễn phí) | ≤ 29.000đ/tháng | > 29.000đ – 39.000đ/tháng | > 39.000đ/tháng | TỰ TÍNH: xem phép tính O2 | Để lãi gộp thực tế đủ hoàn vốn CAC 420.000đ trong ≤ 6 tháng thì tổng chi phí AI (cả nhóm trả tiền lẫn trợ cấp miễn phí) không được vượt 29.000đ/khách trả tiền, còn vượt 39.000đ sẽ đẩy hoàn vốn quá 7 tháng. |
| O3 | Chi phí thu hút mỗi khách trả tiền từ quảng cáo (Paid CAC) | ≤ 383.000đ | > 383.000đ – 426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O3 | Ở lãi gộp cơ sở 71.000đ/tháng, CAC vượt 426.000đ chắc chắn phá vỡ mục tiêu hoàn vốn ≤ 6 tháng ngay cả khi chưa trừ chi phí AI nhóm miễn phí, còn ≤ 383.000đ giữ đệm an toàn 10% cho chi phí miễn phí và biến động giá thầu. |
| G1 | Tỷ lệ rời bỏ khách trả tiền hằng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng | > 5,6% – 8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính G1 | Muốn đạt mục tiêu LTV/CAC ≥ 3 với lãi gộp 71.000đ/tháng và CAC 420.000đ thì khách phải ở lại ít nhất 17,75 tháng (churn ≤ 5,6%/tháng); vượt 8,5%/tháng sẽ kéo LTV/CAC xuống dưới 2,0 (và nếu lấy trung vị AI 12 tháng 21,1% của RevenueCat tương đương churn 12,2%/tháng thì LTV/CAC chỉ còn 1,39). |
| G2 | Thời gian hoàn vốn CAC thực tế (CAC Payback Period) | ≤ 6,0 tháng | > 6,0 – 8,9 tháng | > 8,9 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu Khối 1 yêu cầu hoàn vốn ≤ 6,0 tháng; nếu kéo dài quá 8,9 tháng (nửa vòng đời mục tiêu 17,75 tháng) thì ngay cả khi giữ được churn 5,6%/tháng, tỷ số LTV/CAC vẫn tụt xuống dưới 2,0. |

## Phép tính TỰ TÍNH

Mọi phép tính dưới đây suy trực tiếp từ **Khối 1 · Bài A (Keeply)**: giá gói tháng = `99.000đ`, chi phí AI TB mỗi người trả tiền = `28.000đ/tháng`, chi phí AI nhóm 10% dùng nặng nhất = `85.000đ/tháng`, chi phí AI mỗi người miễn phí = `2.500đ/tháng`, CAC = `420.000đ`, mục tiêu `LTV/CAC ≥ 3` và `hoàn vốn CAC ≤ 6 tháng`.

### L3

- Lãi gộp cơ sở mỗi người trả tiền (chưa gồm nhóm miễn phí) = `99.000 − 28.000 = 71.000đ/tháng`.
- Mục tiêu hoàn vốn CAC ≤ 6 tháng đòi hỏi lãi gộp TB tối thiểu = `420.000 ÷ 6 = 70.000đ/tháng`, tức chi phí AI TB mỗi người trả tiền tối đa = `99.000 − 70.000 = 29.000đ/tháng`.
- Tách chi phí AI TB `28.000đ` của Khối 1 theo tỷ trọng 10% dùng nặng (`85.000đ`) và 90% còn lại: chi phí AI TB của 90% khách còn lại = `(28.000 − 0,10 × 85.000) ÷ 0,90 = 19.500 ÷ 0,90 ≈ 21.667đ/tháng`.
- Giữ nguyên nhóm 90% ở `21.667đ/tháng`, tìm trần chi phí `C_p90` để mức TB không vượt `29.000đ/tháng`: `0,10 × C_p90 + 0,90 × 21.667 = 29.000` → `C_p90 = (29.000 − 19.500) ÷ 0,10 = 95.000đ/tháng` → đặt ngưỡng **Đỏ > 95.000đ/tháng** (sát điểm lỗ trực tiếp `99.000đ/khách`).
- Để nhóm dùng nặng vẫn tự giữ tối thiểu 30% biên lãi gộp (tránh bù chéo sâu, trong khi ở `85.000đ` hiện tại lãi gộp chỉ còn `14.000đ`, hoàn vốn tới `420.000 ÷ 14.000 = 30 tháng`): `C_p90 ≤ 99.000 × (1 − 0,30) = 69.300đ` → đặt ngưỡng **Xanh ≤ 69.000đ/tháng**.

### O2

- Muốn hoàn vốn CAC `420.000đ` trong `≤ 6,0 tháng`, lãi gộp thực tế mỗi khách trả tiền (sau khi trừ toàn bộ chi phí AI của cả nhóm trả tiền và nhóm miễn phí) phải đạt tối thiểu: `420.000 ÷ 6 = 70.000đ/tháng`.
- Suy ra tổng chi phí AI phân bổ tối đa trên mỗi khách trả tiền để giữ mức **Xanh**: `99.000 − 70.000 = 29.000đ/tháng` → đặt **Xanh ≤ 29.000đ/tháng**.
- Nếu tổng chi phí AI phân bổ vượt mức làm hoàn vốn kéo dài quá `7,0 tháng`, lãi gộp thực tế tối thiểu ở mốc 7 tháng = `420.000 ÷ 7 = 60.000đ/tháng` → tổng chi phí AI tương ứng = `99.000 − 60.000 = 39.000đ/tháng` → đặt ngưỡng **Đỏ > 39.000đ/tháng** (biên lãi gộp tụt dưới `60.000 ÷ 99.000 ≈ 60,6%`).

### O3

- Lãi gộp cơ sở mỗi khách trả tiền từ Khối 1 = `99.000 − 28.000 = 71.000đ/tháng`.
- Muốn đạt mục tiêu hoàn vốn `≤ 6,0 tháng`, CAC tối đa cho phép = `6 × 71.000 = 426.000đ/khách trả tiền` → đặt ngưỡng **Đỏ > 426.000đ** (vượt mức này là vỡ mục tiêu hoàn vốn 6 tháng ngay cả khi bỏ qua chi phí AI nhóm miễn phí).
- Dành đệm an toàn 10% cho chi phí AI nhóm miễn phí và biến động giá thầu quảng cáo (tương đương hoàn vốn `≤ 5,4 tháng`): `CAC_xanh = 426.000 × 0,90 = 383.400đ` → làm tròn **Xanh ≤ 383.000đ** (`383.000 ÷ 71.000 ≈ 5,39 tháng`).

### G1

- Lãi gộp mỗi khách trả tiền = `99.000 − 28.000 = 71.000đ/tháng` (không tính trên doanh thu `99.000đ` vì bắt buộc phải trừ chi phí AI `28.000đ`).
- Mục tiêu `LTV / CAC ≥ 3` với `CAC = 420.000đ` → `LTV ≥ 3 × 420.000 = 1.260.000đ`.
- Vòng đời trung bình tối thiểu của khách trả tiền = `1.260.000 ÷ 71.000 ≈ 17,75 tháng`.
- Tỷ lệ rời bỏ hằng tháng tối đa để đạt `LTV / CAC = 3`: `Churn_xanh = 1 ÷ 17,75 ≈ 5,63%` → đặt **Xanh ≤ 5,6%/tháng**.
- Mốc nguy hiểm khi `LTV / CAC` tụt dưới `2,0`: `LTV = 2 × 420.000 = 840.000đ` → vòng đời trung bình = `840.000 ÷ 71.000 ≈ 11,83 tháng` → `Churn_do = 1 ÷ 11,83 ≈ 8,45%` → đặt **Đỏ > 8,5%/tháng**.
- Đối chiếu benchmark ngành (không lấy làm đích): trung vị giữ chân 12 tháng của app AI theo RevenueCat là `21,1%` (`1 − 0,211^(1/12) ≈ 12,16%/tháng` churn) → với churn đó `LTV = 71.000 ÷ 0,1216 ≈ 583.861đ`, `LTV / CAC ≈ 1,39`, không đủ sống.

### G2

- Mục tiêu Khối 1 ghi trực tiếp: hoàn vốn CAC `≤ 6,0 tháng` (ở mức cơ sở Khối 1 chưa cộng nhóm miễn phí: `420.000 ÷ 71.000 ≈ 5,92 tháng`) → đặt **Xanh ≤ 6,0 tháng**.
- Từ phép tính `G1`, vòng đời mục tiêu để đạt `LTV/CAC = 3` là `17,75 tháng`. Nếu thời gian hoàn vốn thực tế vượt quá nửa vòng đời đó (`17,75 ÷ 2 ≈ 8,88 tháng`), tỷ số `LTV/CAC = Vòng đời ÷ Thời gian hoàn vốn` sẽ tụt dưới `2,0` kể cả khi churn không xấu đi → đặt **Đỏ > 8,9 tháng**.
