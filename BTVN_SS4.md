
# BÁO CÁO PHÂN TÍCH: TỐI ƯU CUSTOMER PERSONA & CJM 3 CHẶNG
**Ví điện tử MoMo - Tính năng thanh toán hóa đơn điện nước tự động định kỳ**
**Mã bài tập:** MKT101_S04_BTVN_M4_BT3 | **Vai trò:** Digital Planning Lead

## 1. Mối liên hệ giữa Điểm đau của Persona và 2 điểm rò rỉ hành trình

**Persona đại diện:** Thu Hà, 29 tuổi, chuyên viên kế toán, quản lý chi tiêu gia đình. Đặc điểm cốt lõi là tư duy con số, sợ sai sót, cần minh bạch và tiết kiệm thời gian. Thói quen số: lướt TikTok/Facebook lúc 7h30 và 12h15, ưu tiên thanh toán không tiền mặt.

Điểm đau cốt lõi của Hà không phải là không biết MoMo, mà là không tin tưởng và không muốn mất thời gian xử lý sự cố. Điều này giải thích trực tiếp 2 điểm rò rỉ:

**Rò rỉ 54% ở chặng Cân nhắc:** Hà có hành vi kiểm tra đánh giá 4.3/5 sao và so sánh mã ưu đãi. Khi trang chi tiết ưu đãi hiển thị điều kiện rắc rối, dài và khó hiểu, nó chạm đúng nỗi sợ của một kế toán: sợ bị tính phí ẩn, sợ áp mã sai, sợ mất quyền kiểm soát chi tiêu. Kết quả là cô thoát ra để so sánh đối thủ.

**Rò rỉ 38% ở chặng Chuyển đổi:** Ở bước chọn khung giờ nhận / xác nhận thanh toán tự động, Hà cần sự chắc chắn. Nếu giao diện không hiển thị rõ lịch trừ tiền, số tiền, cách hủy tự động, cô sẽ bỏ giỏ hàng vì sợ bị trừ tiền ngoài ý muốn. Sau mua, việc thiếu lời mời đánh giá khiến MoMo mất cơ hội biến trải nghiệm tốt thành bằng chứng xã hội.

Kết luận: Cả 2 điểm rò rỉ đều không do thiếu traffic, mà do thiếu minh bạch và thiếu kiểm soát trong trải nghiệm.

## 2. Kiểm toán và sửa lỗi: Kênh (Channel) vs Điểm chạm (Touchpoint)

- **Channel (Kênh):** Là môi trường / nền tảng nơi khách hàng xuất hiện. Ví dụ: TikTok, Facebook, App MoMo, Zalo, Email.
- **Touchpoint (Điểm chạm):** Là điểm tương tác cụ thể, có thể đo lường, trong kênh đó. Ví dụ: Video ngắn 15s trên TikTok, Push Notification 8h00 trong App, Banner trang chủ, Màn hình chi tiết ưu đãi, Pop-up xác nhận thanh toán.

| Chặng | Trước đây (Sai) | Sau khi sửa (Đúng) |
| :--- | :--- | :--- |
| **1. Nhận biết** | Channel: Video ngắn | **Channel:** TikTok / Facebook **Touchpoint:** Video ngắn 15s trên bảng tin, Push App 8h00 |
| **2. Cân nhắc** | Channel: Trang chi tiết | **Channel:** App MoMo / Website **Touchpoint:** Màn hình chi tiết ưu đãi, Mục đánh giá 4.3 sao, Công cụ so sánh mã |
| **3. Chuyển đổi & Sau mua** | Channel: Thanh toán | **Channel:** App MoMo / SMS / Email **Touchpoint:** Màn hình chọn khung giờ, Màn hình xác nhận trừ tiền tự động, Thông báo trạng thái đơn, Pop-up mời đánh giá sau 24h |

Nguyên tắc chuẩn hóa: Một Channel có thể chứa nhiều Touchpoint. Không được ghi Channel vào cột Touchpoint.

## 3. Thiết kế lại luồng trải nghiệm Omnichannel liền mạch

**Chặng 1 -> 2: Từ xem sang hiểu trong 30 giây**
Sau khi xem Video TikTok lúc 7h30, người dùng bấm CTA sẽ deep-link thẳng vào màn hình thanh toán hóa đơn trong App, không qua trang chủ. Push 8h00 chỉ gửi cho người đã xem video nhưng chưa mở App.

**Chặng 2: Xóa rào cản điều kiện rắc rối**
Thay đoạn điều kiện dài bằng 3 dòng tóm tắt: (1) Giảm bao nhiêu, (2) Áp cho hóa đơn nào, (3) Hết hạn khi nào. Nút "Áp mã tốt nhất" tự động chọn mã có lợi nhất, loại bỏ việc Hà phải tự so sánh thủ công. Thêm hiển thị đánh giá 4.3/5 sao ngay dưới nút thanh toán.

**Chặng 3: Xóa rào cản chọn giờ và tăng kiểm soát**
Mặc định gợi ý khung giờ thanh toán: Ngày 05 hàng tháng, 9h00. Cho phép đổi trong 1 chạm. Trước khi xác nhận, hiển thị bảng minh bạch: Số tiền dự kiến, Ngày trừ, Cách hủy tự động. Sau khi thanh toán thành công, gửi SMS/Email xác nhận ngay.

**Sau mua: Cơ chế kích hoạt đánh giá**
Sau 24h thanh toán thành công, gửi Push cá nhân hóa: "Hà ơi, hóa đơn điện tháng này đã thanh toán xong, tiết kiệm 15.000đ. Đánh giá giúp MoMo nhé!" + Tặng 1 lượt quay thưởng nếu đánh giá.

## 4. Chuẩn hóa Persona & CJM 3 chặng cho Tab 2 Workbook

### 4.1. Customer Persona - Thu Hà

| Hạng mục | Nội dung |
| :--- | :--- |
| **Tên / Tuổi / Nghề** | Thu Hà, 29 tuổi, Chuyên viên kế toán |
| **Bối cảnh** | Quản lý chi tiêu gia đình, thanh toán hóa đơn điện nước hàng tháng |
| **Mục tiêu** | Thanh toán nhanh, không quên hạn, kiểm soát được số tiền bị trừ |
| **Điểm đau** | Sợ điều kiện ưu đãi rắc rối, sợ bị trừ tiền tự động ngoài ý muốn |
| **Hành vi số** | Lướt TikTok/Facebook 7h30 & 12h15, ưu tiên không tiền mặt, đọc đánh giá trước khi quyết định |
| **Thông điệp then chốt** | "Thanh toán tự động, minh bạch 100%, hủy bất cứ lúc nào" |

### 4.2. CJM 3 Chặng - 5 dòng phân tích

| Chặng | Hành động | Kênh | Điểm chạm | Điểm đau | Giải pháp Nội dung / UX |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Nhận biết** | Lướt TikTok/Facebook buổi sáng | TikTok, Facebook, App MoMo | Video ngắn 15s, Push App 8h00 | Bị nhiễu quảng cáo, không nhớ tính năng | Video: "Quên hóa đơn là quá khứ" + CTA deep-link |
| **2. Cân nhắc** | Xem đánh giá, so sánh mã | App MoMo | Màn hình chi tiết ưu đãi, Mục đánh giá 4.3 sao | Điều kiện rắc rối, thoát 54% | Tóm tắt 3 dòng, Nút "Áp mã tốt nhất", Hiện đánh giá gần nút CTA |
| **3. Chuyển đổi & Sau mua** | Đặt thanh toán tự động, nhận thông báo | App MoMo, SMS, Email | Màn hình chọn giờ, Màn hình xác nhận, Pop-up đánh giá | Sợ trừ tiền sai, thiếu lời mời đánh giá, bỏ giỏ 38% | Gợi ý giờ mặc định, Bảng minh bạch trước khi trừ, Push đánh giá sau 24h + quà |

**Kết luận:** Khi tách đúng Channel - Touchpoint và xử lý nỗi sợ mất kiểm soát của Persona Thu Hà, MoMo có thể giảm đồng thời cả 2 điểm rò rỉ 54% và 38% mà không cần tăng ngân sách quảng cáo.
