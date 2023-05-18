# User story mà tính năng này giải quyết:

## 1 Giao diện website 

[5.1 Giao diện website](https://github.com/Smililyy/Boardgame/wiki/5.1--Giao-di%E1%BB%87n-website)

Với tư cách khách hàng chơi boardgame, tôi muốn thường xuyên cập nhật thông tin sản phẩm boardgame hot và mới nhất.

## 2 Tính năng đăng nhập khách hàng

[5.10 Chức năng đăng nhập khách ](https://github.com/Smililyy/Boardgame/wiki/5.10-Ch%E1%BB%A9c-n%C4%83ng-%C4%91%C4%83ng-nh%E1%BA%ADp)

Với tư cách là khách hàng, tôi muốn mình có thể đăng ký/ đăng nhập/ xem/ chỉnh sửa thông tin cá nhân của mình: Tên, giới tính, ngày sinh, CMND / CCCD, Số điện thoại, Địa chỉ.

Với tư cách là khách hàng, tôi muốn thêm các sản phẩm vào giỏ hàng của mình.

Với tư cách là khách hàng, tôi muốn xem số điểm thưởng tích lũy của mình tại cửa hàng

## 3 Tính năng tìm kiếm và lọc sản phẩm

Với tư cách là khách hàng, tôi muốn xem thông tin của BoardGame,  tên game, giá thuê, số người chơi, độ tuổi, thể loại ,số lượng, thời lượng chơi, tình trạng (còn hàng hay đã hết), số điểm quy đổi của từng loại boardgame

Với tư cách khách hàng, tôi muốn có thể tìm kiếm sản phẩm boardgame dễ dàng với bộ lọc(thể loại, độ tuổi, giá…).

## 4 Tính năng thuê, hỗ trợ và feedback với website

Với tư cách là khách hàng tôi muốn gửi feedback và đánh giá chất lượng sản phẩm bên cạnh đó cũng có thể xem được các đánh giá, reviews về sản phẩm của những người thuê khác.

Với tư cách là khách hàng tôi muốn có một vị trí hỗ trợ khách hàng bao gồm (số điện thoại hoặc email để có thể gửi những vấn đề tôi gặp phải ).

Với tư cách là khách hàng, tôi muốn được gửi báo giá, gửi chỗ BoardGame của tôi với cửa hàng và tôi có thể sẽ được lưu lại lịch sử thuê.

Với tư cách khách hàng, tôi muốn biết các quy định khi thuê một boardgame tại cửa hàng.

## Product Backlog
Product backlog là danh sách các hạng mục công việc hoặc tính năng được ưu tiên giúp đáp ứng mục tiêu sản phẩm và đạt kỳ vọng của dự án


|STT| Yêu cầu         |Mô tả                                                   | Ghi chú                          |
|---|-----------------|--------------------------------------------------------|----------------------------------|
|1. |Hiển thị danh sách các game| Sau khi click vào Board Game khách hàng có thể xem được những thông tin như:  <br /> Tên game, giá thuê,  số người chơi, độ tuổi, thể loại ,số lượng, thời lượng chơi, tình trạng (còn hàng hay đã hết), số điểm quy đổi của từng loại boardgame |
|2. |Lưu lại lịch sử thuê game|Khách hàng sau khi thanh toán cho game thuê, thông tin giao dịch sẽ được chuyển vào CSDL <br/> để lưu trữ để có thể dễ quản lý, chỉnh sửa
|3. |Tạo tài khoản, Đăng nhập| Nếu như chưa có tài khoản, Khách hàng sẽ click vào SignUp và nhập các thông tin như: Họ và tên, ngày sinh,<br /> số điện thoại,  CCCD, tài khoản, mật khẩu, nhập lại mật khẩu và sẽ lưu lại ở trong CSDL cho dễ quản lý.<br/> Nếu như đã có tài khoản khách hàng chỉ cần  click vào Login và nhập tài khoản mật khẩu để đăng nhập|
|4. | Thanh công cụ lọc, tìm kiếm| Tạo công cụ tìm kiếm  theo tên game, mã game, hoặc sử dung công cụ lọc theo loại game, số người chơi, độ tuổi,.. <br/> để có thể tìm kiếm được game phù hợp với yêu cầu với thời gian ít hơn hiệu quả hơn.|
|5. |Chỉnh sửa thông tin cá nhân| Thông tin của khách hàng được lưu trữ trong cơ sở dữ liệu nên khi chỉnh sửa sẽ có những điều kiện ràng buộc từ <br/> quản trị viên như mật khẩu có ít nhất 8 kí tự, tên phải viết hoa,... Nếu nhập sai sẽ không sửa được thông tin.|
|6. | Cổng nạp tiền|Nạp tiền bằng những cách sau: Qua thẻ điện thoại, ngân hàng (mã QR + số tài khoản + nội dung cửa hàng cung cấp),<br/> hoặc qua momo  sau khi nạp thành công tiền khách hàng nạp sẽ đưa về tài khoản và lưu lại trong CSDL như **lịch sử nạp**. <br/>Với trường hợp nhập sai nội dung sẽ <br/> có một phần báo cáo lên admin về tên tài khoản, nội dung nạp, số tiền và đợi admin xử lý ( bonus )
|7. | Thêm tính năng đánh giá ,bình luận|Tính năng đánh giá từ 1-5 sao cho biết mức độ hay, hot của game, tính năng bình luận cho biết sự mô tả của <br/> những người trải  nghiệm trước giúp khách hàng có thêm thông tin từ đó chọn được game phù hợp. 

