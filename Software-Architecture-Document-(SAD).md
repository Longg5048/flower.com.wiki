# Software Architecture Document (SAD)

## 1. Tổng quan về kiến trúc (Architectural Overview)

### 1.1. Mục đích

Tài liệu kiến trúc phần mềm mô tả cấu trúc tổng thể của hệ thống quản lý cửa hàng hoa, bao gồm các thành phần chính, cách thức hoạt động, lưu trữ dữ liệu và giao tiếp giữa các thành phần.

Tài liệu giúp lập trình viên, kiểm thử viên và các bên liên quan hiểu rõ cách hệ thống được thiết kế, phát triển và vận hành.

### 1.2. Mô tả bài toán

Hệ thống được xây dựng nhằm hỗ trợ hoạt động kinh doanh của một cửa hàng hoa duy nhất, bao gồm website bán hoa trực tuyến và phần mềm quản lý tại cửa hàng.

Hệ thống có ba nhóm thành phần chính:

- **Website khách hàng:** Cho phép khách hàng xem danh sách hoa, tìm kiếm sản phẩm, xem chi tiết sản phẩm, đặt hàng, thanh toán và theo dõi trạng thái đơn hàng.
- **Phần mềm quản lý cửa hàng (Admin Dashboard/POS):** Hỗ trợ nhân viên và chủ cửa hàng quản lý sản phẩm, số lượng tồn kho, đơn hàng, khách hàng, thanh toán và doanh thu.
- **Chức năng giao hàng:** Hỗ trợ quản lý thông tin giao hàng, cập nhật trạng thái giao hàng và theo dõi quá trình giao đơn cho khách hàng. Nếu chưa xây dựng ứng dụng riêng cho shipper, chức năng này được quản lý trực tiếp trên phần mềm cửa hàng.

### 1.3. Phong cách kiến trúc được lựa chọn

Hệ thống sử dụng **kiến trúc đa tầng (Layered Architecture – 3-Tier)** vì phù hợp với quy mô một cửa hàng, dễ triển khai, dễ kiểm thử và thuận tiện bảo trì.

Kiến trúc gồm ba tầng:

1. **Presentation Layer (Tầng giao diện):** Hiển thị website bán hoa và giao diện quản lý cửa hàng.
2. **Business Logic Layer (Tầng nghiệp vụ):** Xử lý các chức năng đặt hàng, thanh toán, quản lý sản phẩm, cập nhật tồn kho và phân quyền người dùng.
3. **Data Access Layer (Tầng truy cập dữ liệu):** Thực hiện truy vấn, thêm, sửa, xóa và quản lý dữ liệu trong cơ sở dữ liệu.

Các tầng được tổ chức riêng biệt nhằm giảm sự phụ thuộc giữa giao diện, nghiệp vụ và dữ liệu.

## 2. Các góc nhìn kiến trúc (Architectural Views – 4+1 View Model)

### 2.1. Góc nhìn logic (Logical View)

Góc nhìn logic mô tả cấu trúc các module và mối quan hệ giữa các thành phần bên trong hệ thống.

Các module chính bao gồm:

- **Customer:** Quản lý thông tin khách hàng.
- **Product:** Quản lý sản phẩm hoa, danh mục và giá bán.
- **Inventory:** Quản lý số lượng hoa tồn kho tại cửa hàng.
- **Order:** Quản lý đơn hàng và chi tiết đơn hàng.
- **Payment:** Quản lý thông tin và trạng thái thanh toán.
- **Delivery:** Quản lý thông tin giao hàng và trạng thái giao nhận.
- **User & Authorization:** Quản lý tài khoản, vai trò và quyền truy cập của nhân viên, chủ cửa hàng.
- **Report:** Tổng hợp doanh thu và thống kê hoạt động kinh doanh.

### 2.2. Góc nhìn tiến trình (Process View)

Góc nhìn tiến trình mô tả luồng hoạt động của hệ thống khi khách hàng và nhân viên thực hiện các thao tác.

Luồng xử lý đơn hàng trực tuyến:

1. Khách hàng truy cập website và chọn sản phẩm hoa.
2. Khách hàng thêm sản phẩm vào giỏ hàng và nhập thông tin đặt hàng.
3. Hệ thống kiểm tra thông tin sản phẩm và số lượng tồn kho.
4. Hệ thống ghi nhận đơn hàng và cập nhật tồn kho một cách an toàn.
5. Khách hàng thực hiện thanh toán theo phương thức được hỗ trợ.
6. Hệ thống cập nhật trạng thái đơn hàng dựa trên kết quả xử lý thanh toán.
7. Nhân viên cửa hàng tiếp nhận và chuẩn bị đơn hàng.
8. Đơn hàng được giao cho khách hàng thông qua phương thức giao hàng đã chọn.
9. Hệ thống cập nhật trạng thái giao hàng và hoàn tất đơn hàng.

Luồng xử lý đơn hàng trực tiếp tại cửa hàng:

1. Nhân viên đăng nhập vào phần mềm quản lý.
2. Nhân viên chọn sản phẩm và nhập số lượng khách mua.
3. Hệ thống kiểm tra tồn kho.
4. Nhân viên xác nhận đơn hàng và thực hiện thanh toán.
5. Hệ thống lưu đơn hàng, cập nhật tồn kho và ghi nhận doanh thu.

### 2.3. Góc nhìn triển khai (Deployment View)

Góc nhìn triển khai mô tả cách các thành phần phần mềm được bố trí trên các thiết bị và hạ tầng sử dụng thực tế.

Các thành phần triển khai dự kiến:

- **Thiết bị khách hàng:** Máy tính hoặc điện thoại dùng để truy cập website bán hoa.
- **Thiết bị tại cửa hàng:** Máy tính hoặc thiết bị POS dùng để quản lý sản phẩm, đơn hàng và thanh toán.
- **Máy chủ ứng dụng:** Xử lý các yêu cầu từ website và phần mềm quản lý.
- **Máy chủ cơ sở dữ liệu:** Lưu trữ thông tin sản phẩm, khách hàng, đơn hàng, tồn kho và thanh toán.
- **Dịch vụ bên thứ ba:** Cổng thanh toán trực tuyến và dịch vụ vận chuyển nếu hệ thống có tích hợp.

### 2.4. Góc nhìn vật lý (Physical View)

Góc nhìn vật lý mô tả môi trường hoạt động của hệ thống tại một cửa hàng hoa duy nhất.

Hệ thống gồm:

- Website trực tuyến, nơi khách hàng xem sản phẩm và đặt hàng.
- Máy chủ ứng dụng và cơ sở dữ liệu được triển khai trên máy chủ phù hợp hoặc nền tảng đám mây.
- Các dịch vụ bên ngoài hỗ trợ thanh toán và vận chuyển.


### 2.5. Góc nhìn kịch bản (Scenarios / Use Cases)

Góc nhìn kịch bản mô tả những tình huống sử dụng tiêu biểu để kiểm tra thiết kế kiến trúc.

Các kịch bản chính:

- Khách hàng tìm kiếm và xem thông tin sản phẩm hoa.
- Khách hàng đặt mua hoa trực tuyến.
- Nhân viên tạo đơn hàng trực tiếp tại cửa hàng.
- Nhân viên cập nhật thông tin sản phẩm và tồn kho.
- Chủ cửa hàng quản lý tài khoản và phân quyền nhân viên.
- Chủ cửa hàng xem báo cáo doanh thu.
- Khách hàng thanh toán và theo dõi trạng thái đơn hàng.
- Nhân viên cập nhật tình trạng chuẩn bị và giao hàng.
- Hệ thống xử lý trường hợp nhiều khách hàng cùng đặt mua sản phẩm cuối cùng.


## 3. Kiến trúc dữ liệu (Data Architecture)

### 3.1. Công nghệ lưu trữ dữ liệu

Hệ thống dự kiến sử dụng cơ sở dữ liệu quan hệ như **MySQL** để lưu trữ dữ liệu nghiệp vụ.

Các dữ liệu được quản lý gồm thông tin khách hàng, tài khoản, sản phẩm hoa, danh mục sản phẩm, tồn kho, đơn hàng, chi tiết đơn hàng, thanh toán và nhà cung cấp.


### 3.2. Các thực thể chính

- **Customer:** Lưu thông tin khách hàng.
- **User:** Lưu tài khoản nhân viên và chủ cửa hàng.
- **Role:** Xác định vai trò và quyền hạn người dùng.
- **Category:** Quản lý danh mục hoa.
- **Product:** Lưu thông tin sản phẩm, giá bán và mô tả.
- **Inventory:** Quản lý số lượng tồn kho tại cửa hàng.
- **Supplier:** Lưu thông tin nhà cung cấp hoa.
- **Order:** Lưu thông tin chung của đơn hàng.
- **OrderDetail:** Lưu danh sách sản phẩm và số lượng trong từng đơn hàng.
- **Payment:** Lưu thông tin và trạng thái thanh toán.
- **Delivery:** Lưu thông tin giao hàng và trạng thái giao nhận.

Danh sách thực thể cuối cùng sẽ được điều chỉnh theo các chức năng thực tế mà nhóm triển khai.

### 3.3. Nguyên tắc thiết kế dữ liệu

- Mỗi bảng cần có khóa chính để xác định duy nhất từng bản ghi.
- Sử dụng khóa ngoại để thiết lập các mối quan hệ giữa những bảng liên quan.
- Tránh lưu trữ trùng lặp dữ liệu không cần thiết.
- Thiết kế cơ sở dữ liệu hướng tới chuẩn hóa 3NF để hạn chế dư thừa và các bất thường khi thêm, sửa hoặc xóa dữ liệu.
- Sử dụng giao dịch cơ sở dữ liệu khi tạo đơn hàng và cập nhật tồn kho để đảm bảo tính nhất quán.
- Sao lưu dữ liệu định kỳ và kiểm tra khả năng khôi phục khi có sự cố.

## 4. Quản lý rủi ro và các quyết định kiến trúc (Architectural Decisions)

### 4.1. Lựa chọn kiến trúc

Nhóm lựa chọn kiến trúc đa tầng 3-Tier vì hệ thống chỉ phục vụ một cửa hàng hoa. Kiến trúc này có cấu trúc đơn giản, dễ hiểu và phù hợp với khả năng triển khai, kiểm thử và bảo trì của nhóm.

Việc phân chia các tầng giúp nhóm có thể thay đổi giao diện hoặc bổ sung nghiệp vụ mà không phải sửa đổi toàn bộ hệ thống.

### 4.2. Lựa chọn công nghệ

Công nghệ cụ thể được lựa chọn dựa trên yêu cầu dự án và kiến thức của nhóm. Các phương án tham khảo gồm:

- **Frontend:** HTML, CSS, JavaScript hoặc React để xây dựng giao diện website.
- **Backend:** PHP hoặc Node.js để xử lý nghiệp vụ.
- **Database:** MySQL hoặc PostgreSQL để lưu trữ dữ liệu.
- **API:** REST API để kết nối giao diện với máy chủ và tích hợp các dịch vụ bên ngoài.


### 4.3. Các rủi ro và biện pháp xử lý

- **Máy chủ gặp sự cố:** Sao lưu dữ liệu định kỳ, giám sát hệ thống và xây dựng phương án khôi phục.
- **Lượng truy cập tăng cao:** Tối ưu truy vấn cơ sở dữ liệu, hình ảnh và tài nguyên giao diện.
- **Bán vượt tồn kho:** Kiểm tra số lượng trước khi xác nhận đơn hàng và sử dụng giao dịch cập nhật tồn kho an toàn.
- **Rò rỉ thông tin:** Sử dụng HTTPS, băm mật khẩu, phân quyền truy cập và ghi nhật ký thao tác quan trọng.
- **Lỗi thanh toán:** Kiểm tra kết quả giao dịch từ cổng thanh toán trước khi cập nhật trạng thái đơn hàng.
- **Lỗi tích hợp vận chuyển:** Kiểm tra phản hồi API và xử lý các trường hợp yêu cầu thất bại.