# BoardGame Management
Ứng dụng quản lý bán boardgame
## 1. Thành viên thực hiện
**Thông tin chi tiết các thành viên**

| STT  | MSSV | Họ và tên | Lớp |
| ------------- |-------------|------------|------------|
| 1 | 21522159 | Nguyễn Thành Huy | KHCL2021.2 |
| 2 | 21522106 | Hoàng Ngọc Hồng | KHCL2021.2 |
| 3 | 21522109 | Từ Thị Huệ | TMCL2021 |
| 4 | 21522592 | Nguyễn Trần Hội Thắng | TMCL2021 |

## 2. Mục đích xây dựng và khảo sát nhu cầu 

**Mục đích xây dựng ứng dụng**
  * Xây dựng một nền tảng liên quan đến việc bán boardgame cho khách hàng, giúp khách hàng tiếp cận đến việc mua sắm, tham khảo , theo dõi... liến quan đến boardgame.
  * Nâng cao khả năng bảo mật, tính minh bạch trong việc buôn bán sản phẩm.
  * Thay thế các ứng dụng quản lý lỗi thời.

**Khảo sát nhu cầu**

  * Nhu cầu của người bán hàng:
    * Quản lý yêu cầu thuê sản phẩm của khách hàng.
    * Cập nhật thông tin cá nhân của khách hàng.
    * Biết được thời gian khách hàng thuê sản phẩm cũng như thời gian hết hạn thuê sản phẩm.
    * Lưu danh sách các khách hàng thân thiết để tặng quà.
    * Tích điểm , tặng voucher cho khách hàng.

  * Nhu cầu của khách hàng:
    * Cập nhật, chỉnh sửa thông tin cá nhân.
    * Xem danh sách các sản phẩm.
    * Xem tình trạng sản phẩm (còn hàng hay đã hết ).
    * Xem giá của sản phẩm.
    * Gửi yêu cầu đăng ký giữ chỗ sản phẩm.


![Nhu cầu sử dụng web của khách hàng](https://github.com/Smililyy/Boardgame/blob/main/Yeu-cau-sd.png)


## 3. Yêu cầu chức năng

**Phần mềm quản lý của admin:**
  * Quản lí thông tin cá nhân của khách hàng.
    * Hiển thị thông tin khách thuê: ID_KH, Tên_KH, CMND / CCCD, Số điện thoại, Địa chỉ, Điểm tích lũy, Độ uy tín của khách hàng, loại khách hàng.
    * Tìm kiếm khách hàng theo tên, địa chỉ,... 
    * Thêm, xóa, sửa thông tin khách hàng.

  * Quản lý BoardGame
    *  Hiển thị thông tin của boardGame: ID_BG, Tên_BG, số người chơi, số lượng tồn kho, số lượng ban đầu, thể loại, số người chơi, mô tả, độ tuổi, giá, điểm quy đổi.
    *  Tìm kiếm các BG theo tên, thể loại,..
    *  Thêm, xóa, sửa thông tin BoardGame.
  *  Quản lý chi tiết cho thuê
     * Hiển thị các thông tin: ID BoardGame thuê, ID_KH ,số lượng, số ngày cho thuê, Tổng cộng tiền, điểm quy đổi, điểm tích lũy.
     * In chi tiết cho thuê.
     <p>
   > Tổng cộng tiền: 
    <p>Dưới 3 ngày: Mức giá thuê trả 100% chi phí + tiền phạt nếu quá hạn
    <p>Dưới 7 ngày: Mức giá thuê trả 95% chi phí + tiền phạt nếu quá hạn
    <p>Dưới 30 ngày: Mức giá thuê trả 80% chi phí + tiền phạt nếu quá hạn
    <p>Giảm 50% tiền cọc ưu đãi cho khách hàng thuê trên 3 tháng
    <p>Quy đổi điểm:
    <p>Thuê board game với mỗi 10.000 đồng = 1 điểm<p>

  *  Chiếc khấu cho khách hàng
     * Điểm thuê game point (có chức năng đổi 10 point = 1 lần thuê board game trong danh sách cho trước miễn phí trong 1 ngày)
     * Đổi số điểm tương ứng để thuê game
  * Báo cáo doanh thu.
    * Truy vấn và thống kê doanh số, báo cáo tồn kho của các BG theo tháng, năm.
    * In ấn báo cáo
  * Tích điểm , tặng voucher cho khách hàng.

    <p>
  > Ưu đãi hội viên:
   <p>Cấp bạc: giảm 15% chi phí đã được giảm giá
   <p>Cấp vàng: giảm 20% chi phí đã được giảm giá
   <p>Cấp Bạch kim: giảm 25% chi phí đã được giảm giá
   <p>Cấp Kim cương: giảm 30% chi phí đã được giảm giá 
    <p>

**Website Khách hàng sử dụng:**
  * Cập nhật, chỉnh sửa thông tin cá nhân (tài khoản, mật khẩu,...).
  * Hiển thị game hot hiện tại , các game được khuyến mãi.
  * Thông tin game ( thể loại, số lượng người chơi ,...)
  * Xem danh sách các game (các game được chia theo từng thể loại).
  * Xem tình trạng game(còn hay đã hết).
  * Xem giá của sản phẩm.
  * Thông tin điểm tích lũy.
  * Gửi yêu cầu đăng ký giữ chỗ sản phẩm.
  * Yêu cầu tư vấn hỗ trợ từ quản trị viên.
  * Hiển thị quy định khi thuê game.



