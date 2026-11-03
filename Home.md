<div align="center">

# 🌸 FlowerFlow

**Website bán hoa tươi trực tuyến kèm hệ thống quản lý cửa hàng**

![Vercel](https://img.shields.io/badge/Hosting-Vercel-111111?logo=vercel&logoColor=white)
![Firebase](https://img.shields.io/badge/Dữ_liệu-Firebase-111111?logo=firebase&logoColor=white)
![JavaScript](https://img.shields.io/badge/Code-JavaScript-111111?logo=javascript&logoColor=white)
![Tests](https://img.shields.io/badge/Kiểm_thử-Unit_·_Emulator_·_Playwright-111111)

[Yêu cầu chức năng](Functional-Requirements) · [Yêu cầu phi chức năng](Non‐Functional-Requirements) · [Kiến trúc phần mềm](Software-Architecture-Document)

</div>

---

## 📌 Tầm nhìn sản phẩm

FlowerFlow giúp khách hàng **tìm, chọn và đặt hoa trong vài phút**, đồng thời giúp chủ cửa hàng **quản lý sản phẩm, tồn kho, đơn hàng và doanh thu** ở cùng một nơi.

| 🛍️ Khách hàng | 🧑‍💼 Nhân viên quản lý | 👑 Chủ cửa hàng |
| --- | --- | --- |
| Tìm và lọc hoa theo loài, dịp, màu, giá | Xác nhận và cập nhật trạng thái đơn | Toàn quyền nhân viên quản lý |
| Tùy chọn bó hoa, thiệp, gói quà | Quản lý sản phẩm, tồn kho, danh mục | Cấp và thu hồi quyền quản lý |
| Thanh toán COD, QR hoặc VNPay | Duyệt đánh giá, trả lời lời nhắn | Xuất báo cáo doanh thu ra Excel |
| Theo dõi đơn, đánh giá kèm ảnh | Xác minh thanh toán QR, xem báo cáo doanh thu | |

## 🎯 Mục tiêu chính

1. **Mua hoa nhanh và thuận tiện**: từ lúc chọn hoa đến khi đặt xong chỉ qua 3 bước (giỏ hàng → thanh toán → xác nhận).
2. **Không bán vượt tồn kho**: kho được giữ chỗ ngay khi đặt đơn và tự trả lại nếu đơn quá hạn.
3. **Giá và thanh toán chính xác**: mọi khoản tiền đều do máy chủ tính lại, không tin số liệu từ trình duyệt.
4. **Giảm thao tác thủ công** cho cửa hàng nhờ trang quản trị và báo cáo tự động.

## 🏗️ Kiến trúc tổng quan

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111111','primaryTextColor':'#ffffff','primaryBorderColor':'#000000','lineColor':'#111111','textColor':'#111111','secondaryColor':'#111111','tertiaryColor':'#ffffff','clusterBkg':'#f2f2f2','clusterBorder':'#111111','edgeLabelBackground':'#ffffff','actorBkg':'#111111','actorBorder':'#000000','actorTextColor':'#ffffff','actorLineColor':'#111111','signalColor':'#111111','signalTextColor':'#111111','labelBoxBkgColor':'#111111','labelTextColor':'#ffffff','sequenceNumberColor':'#ffffff','noteBkgColor':'#f2f2f2','noteTextColor':'#111111','stateBkg':'#111111','stateLabelColor':'#ffffff','transitionColor':'#111111','transitionLabelColor':'#111111','specialStateColor':'#111111','compositeBackground':'#f2f2f2'}}}%%
flowchart TB
    KH["Khách hàng"]
    QL["Quản lý / Chủ cửa hàng"]

    subgraph V["▲ Vercel"]
        direction LR
        WEB["Website<br/>HTML · CSS · JavaScript"]
        API["API serverless<br/>đơn hàng · thanh toán · sản phẩm"]
    end

    subgraph F["Firebase"]
        direction LR
        AUTH["Đăng nhập<br/>Email · Google"]
        DB[("Firestore<br/>sản phẩm · đơn · đánh giá")]
    end

    PAY["VNPay · VietQR"]
    GH["GitHub Actions<br/>kiểm thử · sao lưu"]

    KH --> WEB
    QL --> WEB
    WEB --> API
    WEB --> AUTH
    API --> DB
    API <--> PAY
    GH -.-> DB
```

## 🛒 Luồng mua hàng

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111111','primaryTextColor':'#ffffff','primaryBorderColor':'#000000','lineColor':'#111111','textColor':'#111111','secondaryColor':'#111111','tertiaryColor':'#ffffff','clusterBkg':'#f2f2f2','clusterBorder':'#111111','edgeLabelBackground':'#ffffff','actorBkg':'#111111','actorBorder':'#000000','actorTextColor':'#ffffff','actorLineColor':'#111111','signalColor':'#111111','signalTextColor':'#111111','labelBoxBkgColor':'#111111','labelTextColor':'#ffffff','sequenceNumberColor':'#ffffff','noteBkgColor':'#f2f2f2','noteTextColor':'#111111','stateBkg':'#111111','stateLabelColor':'#ffffff','transitionColor':'#111111','transitionLabelColor':'#111111','specialStateColor':'#111111','compositeBackground':'#f2f2f2'}}}%%
sequenceDiagram
    autonumber
    participant K as Khách hàng
    participant W as Website
    participant A as API đơn hàng
    participant D as Firestore

    K->>W: Chọn hoa, thêm vào giỏ
    K->>W: Mở trang thanh toán, chọn khu vực giao
    W->>A: Xin báo giá (quote)
    A->>D: Đọc giá, tồn kho, ưu đãi, phí giao
    A-->>W: Tổng tiền đã xác minh
    K->>W: Bấm "Đặt hàng" → "Xác nhận đặt hàng"
    W->>A: Tạo đơn (create)
    A->>D: Kiểm tra lại + giữ chỗ tồn kho
    A-->>W: Mã đơn hàng
    W-->>K: Chuyển tới trang theo dõi đơn
```

## 📦 Vòng đời đơn hàng

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111111','primaryTextColor':'#ffffff','primaryBorderColor':'#000000','lineColor':'#111111','textColor':'#111111','secondaryColor':'#111111','tertiaryColor':'#ffffff','clusterBkg':'#f2f2f2','clusterBorder':'#111111','edgeLabelBackground':'#ffffff','actorBkg':'#111111','actorBorder':'#000000','actorTextColor':'#ffffff','actorLineColor':'#111111','signalColor':'#111111','signalTextColor':'#111111','labelBoxBkgColor':'#111111','labelTextColor':'#ffffff','sequenceNumberColor':'#ffffff','noteBkgColor':'#f2f2f2','noteTextColor':'#111111','stateBkg':'#111111','stateLabelColor':'#ffffff','transitionColor':'#111111','transitionLabelColor':'#111111','specialStateColor':'#111111','compositeBackground':'#f2f2f2'}}}%%
stateDiagram-v2
    direction LR
    [*] --> ChoXacNhan: Khách đặt đơn
    ChoXacNhan: Chờ xác nhận
    DangChuanBi: Đang chuẩn bị
    DangGiao: Đang giao
    DaGiao: Hoàn thành
    DaHuy: Đã hủy

    ChoXacNhan --> DangChuanBi: Cửa hàng xác nhận
    DangChuanBi --> DangGiao: Giao cho shipper
    DangGiao --> DaGiao: Khách nhận hoa
    ChoXacNhan --> DaHuy: Hủy / quá hạn thanh toán
    DangChuanBi --> DaHuy: Hủy
    DangGiao --> DaHuy: Giao thất bại
    DaGiao --> [*]
    DaHuy --> [*]
```

> ⏱️ **Thời gian giữ hàng khi chưa thanh toán:** QR 30 phút · VNPay 15 phút · COD 24 giờ. Quá hạn, hàng tự trả lại kho.

## 🧭 Phạm vi

| Hạng mục | Nội dung |
| --- | --- |
| **Người dùng** | Khách mua hoa, nhân viên quản lý, chủ cửa hàng |
| **Nền tảng** | Website (máy tính và điện thoại) + trang quản trị |
| **Chức năng cốt lõi** | Danh mục và tìm kiếm, giỏ hàng, đặt hàng, thanh toán, theo dõi đơn, đánh giá |
| **Quản trị** | Sản phẩm, tồn kho, danh mục, ưu đãi, khu vực giao, đơn hàng, doanh thu, người dùng |
| **Ngoài phạm vi** | Nhiều chi nhánh, ứng dụng di động riêng, thanh toán thẻ tín dụng trực tiếp |

## 📚 Tài liệu liên quan

| Trang | Nội dung |
| --- | --- |
| 📋 [Yêu cầu chức năng](Functional-Requirements) | Danh sách chức năng cho khách hàng và quản trị |
| ⚡ [Yêu cầu phi chức năng](Non‐Functional-Requirements) | Hiệu năng, bảo mật, sao lưu, kiểm thử |
| 🏛️ [Kiến trúc phần mềm](Software-Architecture-Document) | Thành phần hệ thống, dữ liệu, triển khai |