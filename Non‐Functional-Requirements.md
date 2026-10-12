1. Giới thiệu

Tài liệu này mô tả các yêu cầu phi chức năng của hệ thống quản lý cửa hàng hoa, bao gồm website đặt hoa trực tuyến, phần mềm quản lý tại cửa hàng và hệ thống hỗ trợ giao hàng. Các yêu cầu nhằm đảm bảo hệ thống hoạt động ổn định, có hiệu năng tốt, bảo mật dữ liệu và dễ dàng mở rộng trong tương lai.

2. Tính sẵn sàng và độ tin cậy (Availability & Reliability)

-Hoạt động liên tục: Hệ thống phải hoạt động 24/7, với thời gian hoạt động (uptime) đạt tối thiểu 99,9%.
-Chịu tải cao:Hệ thống phải duy trì hoạt động ổn định trong các dịp lễ lớn như 14/2, 8/3 và 20/10, kể cả khi lượng truy cập tăng gấp 10–20 lần so với ngày thường.
-Sao lưu dữ liệu: Dữ liệu đơn hàng và doanh thu phải được tự động sao lưu định kỳ, dự kiến mỗi ngày một lần.
-Khôi phục dữ liệu: Khi xảy ra sự cố, hệ thống phải hỗ trợ khôi phục dữ liệu từ bản sao lưu nhằm hạn chế mất mát thông tin và gián đoạn hoạt động.

3. Hiệu năng (Performance)

- Thời gian tải trang: Trang chọn hoa phải tải trong không quá 2 giây trong điều kiện vận hành và tải đã được xác định.
- Thời gian xử lý thanh toán: Thao tác thanh toán tại máy POS phải được hệ thống xử lý trong dưới 1 giây, không tính thời gian chờ phản hồi từ ngân hàng hoặc bên cung cấp dịch vụ thanh toán.
- Đồng bộ tồn kho: Khi khách hàng đặt mua sản phẩm cuối cùng, số lượng tồn kho phải được cập nhật đồng bộ trên website và phần mềm quản lý cửa hàng theo thời gian thực hoặc với độ trễ không quá 5 giây.
-Tránh bán vượt tồn kho: Hệ thống phải kiểm tra và cập nhật tồn kho an toàn khi nhiều khách hàng đặt cùng một sản phẩm gần như đồng thời.

4. Tính bảo mật (Security)

- Bảo mật thanh toán: Việc xử lý thông tin thẻ thanh toán phải tuân thủ các yêu cầu PCI DSS áp dụng. Ưu tiên sử dụng cổng thanh toán uy tín như MoMo hoặc VNPAY để hạn chế việc hệ thống trực tiếp lưu trữ dữ liệu thẻ.
- Bảo vệ mật khẩu: Mật khẩu người dùng phải được băm bằng thuật toán chuyên dụng, chẳng hạn bcrypt, với cấu hình phù hợp.
- Mã hóa dữ liệu truyền tải: Giao tiếp giữa máy khách và máy chủ phải sử dụng HTTPS/TLS.
- Phân quyền người dùng: Nhân viên bán hàng chỉ được xem thông tin cần thiết và tạo đơn hàng theo quyền hạn được cấp.
- Quyền quản lý: Quản lý hoặc chủ cửa hàng mới được phép thực hiện các thao tác nhạy cảm như điều chỉnh doanh thu, áp dụng mã giảm giá lớn hoặc xem báo cáo tài chính.
- Kiểm soát truy cập: Các thao tác quan trọng phải được xác thực quyền và ghi nhật ký để phục vụ kiểm tra khi cần thiết.

5. Tính mở rộng và khả năng bảo trì (Scalability & Maintainability)

- Mở rộng chi nhánh: Kiến trúc phần mềm phải hỗ trợ phát triển từ một cửa hàng thành chuỗi khoảng 10 cửa hàng mà không cần xây dựng lại toàn bộ hệ thống.
- Dễ bảo trì: Mã nguồn cần được tổ chức thành các module rõ ràng, có quy ước lập trình thống nhất và tài liệu hướng dẫn.

6. Tiêu chí kiểm thử và nghiệm thu

- Kiểm thử khả năng hoạt động liên tục và phương án khôi phục dữ liệu.
- Kiểm thử tải ở mức tăng 10–20 lần so với lưu lượng ngày thường.
- Đo thời gian tải trang chọn hoa và thời gian xử lý thanh toán trong điều kiện kiểm thử đã thống nhất.
- Kiểm thử đồng bộ tồn kho khi nhiều khách hàng đặt mua sản phẩm cuối cùng.
- Kiểm thử quyền truy cập của nhân viên, quản lý và chủ cửa hàng.


