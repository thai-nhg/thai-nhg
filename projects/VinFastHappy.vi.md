# VinFastHappy · [Website](https://vinfasthappy.com)

[English](./VinFastHappy.md) · **Tiếng Việt**

**Website thương mại và nền tảng vận hành nội bộ cho một doanh nghiệp kinh doanh xe điện VinFast**

**Mã nguồn:** Repository thương mại riêng tư

VinFastHappy kết nối website giới thiệu sản phẩm với công việc vận hành hằng ngày của đội ngũ. Khách truy cập có thể xem các dòng xe, đọc tin tức, tìm cửa hàng và gửi yêu cầu tư vấn. Nhân sự được cấp quyền sử dụng các trang quản trị để cập nhật thông tin phục vụ những trải nghiệm đó.

> Tài liệu này giới thiệu hệ thống mà không công bố mã nguồn, thông tin khách hàng, dữ liệu kinh doanh, thông tin truy cập hoặc ảnh chụp giao diện nội bộ.

### Tổng quan dự án

| | |
|---|---|
| **Sản phẩm** | Website công khai và các trang quản trị theo vai trò |
| **Vai trò** | Lập trình viên duy nhất: phân tích yêu cầu, thiết kế hệ thống, giao diện, API, mô hình dữ liệu, xác thực, kiểm thử, triển khai và vận hành production |
| **Frontend** | Next.js App Router, React, TypeScript, Tailwind CSS |
| **Backend** | ASP.NET Core, Entity Framework Core, REST API |
| **Dữ liệu và hình ảnh** | PostgreSQL trên Neon, Cloudinary |
| **Tích hợp** | Email giao dịch Brevo, Google Analytics 4, Google Search Console |
| **Hạ tầng và phát hành** | Cloudflare, Railway, GitHub Actions |
| **Kiểm thử** | Unit test xUnit, integration test PostgreSQL, end-to-end test Playwright, contract test frontend |

### Hệ thống hỗ trợ những gì

| Nhóm chức năng | Khả năng |
|---|---|
| **Website công khai** | Danh mục xe có bộ lọc và sắp xếp, chi tiết sản phẩm, tin tức, trang chính sách, thông tin cửa hàng và yêu cầu liên hệ kèm đồng ý xử lý dữ liệu. |
| **Nội dung và sản phẩm** | Quy trình quản lý sản phẩm, nhóm bộ lọc, danh mục, bài viết, thiết lập website và thư viện Media dùng chung cho nhân sự. |
| **Vận hành** | Quản lý cửa hàng và nhân sự, thông báo nội bộ, xử lý lead có email thông báo và trang quản trị đơn hàng. |
| **Hiệu quả website** | Dashboard cho quản lý, kết hợp sự kiện first-party không dùng cookie với dữ liệu Google Analytics 4 và Search Console. |
| **Kiểm soát truy cập và dữ liệu cá nhân** | Đăng nhập nhân sự, phân quyền theo vai trò, giới hạn dữ liệu theo cửa hàng, khôi phục mật khẩu, lịch sử thao tác, thời hạn lưu trữ và xuất hoặc ẩn danh dữ liệu cá nhân theo yêu cầu. |

Mã nguồn cũng có luồng tài khoản khách hàng, thanh toán và đặt lịch dịch vụ. Các luồng này được kiểm soát bằng cờ phát hành và **chưa thuộc trải nghiệm production công khai** được mô tả ở đây.

### Những gì tôi xây dựng

Tôi một mình xây dựng và vận hành toàn bộ ứng dụng, từ phân tích yêu cầu đến production:

- Viết tài liệu yêu cầu và thiết kế (BRD, PRD, SRS, design system) làm nền cho hệ thống.
- Xây dựng các trang công khai đáp ứng nhiều kích thước màn hình và trang làm việc theo vai trò bằng Next.js, React và TypeScript.
- Phát triển API và tầng nghiệp vụ ASP.NET Core cho sản phẩm, nội dung, cửa hàng, yêu cầu khách hàng và quản trị.
- Thiết kế dữ liệu quan hệ bằng Entity Framework Core và PostgreSQL, bao gồm migration khi tính năng thay đổi.
- Triển khai xác thực nhân sự, kiểm tra quyền, khôi phục mật khẩu và khả năng theo dõi lịch sử thao tác.
- Tích hợp Cloudinary để lưu trữ hình ảnh, Brevo để gửi email giao dịch, và xây dựng quy trình từ CI qua staging đến production.
- Xây dựng dashboard hiệu quả website và các tính năng dữ liệu cá nhân: ghi nhận đồng ý, audit kèm thông tin request, thời hạn lưu trữ và yêu cầu về dữ liệu cá nhân.
- Viết test tự động ở từng tầng: tầng nghiệp vụ, hành vi trên PostgreSQL, độ phủ phân quyền của API và luồng trên trình duyệt.

### Kiến trúc

![Kiến trúc production của VinFastHappy](../assets/VinFastHappy/architecture.png)

*File gốc chỉnh sửa được: [architecture.drawio](../assets/VinFastHappy/architecture.drawio)*

```mermaid
flowchart LR
    Visitor[Khách truy cập và nhân sự] --> Edge[Cloudflare<br/>DNS, proxy, HTTPS]
    Edge --> Web[Next.js trên Railway<br/>Giao diện và lớp API cùng origin]
    Web -->|kết nối dịch vụ riêng| API[ASP.NET Core API trên Railway]
    API --> DB[(PostgreSQL trên Neon)]
    API --> Media[Lưu trữ hình ảnh trên Cloudinary]
    API --> Mail[Email qua Brevo]
    API --> Google[GA4 và Search Console]
```

Trình duyệt truy cập trang và gửi yêu cầu `/api/*` qua ứng dụng Next.js. Next.js chuyển tiếp yêu cầu API đến dịch vụ ASP.NET Core trong mạng riêng. Dữ liệu nghiệp vụ được lưu trên PostgreSQL; hình ảnh tải lên được lưu trên Cloudinary. API gửi email qua Brevo và đọc báo cáo Google Analytics 4, Search Console cho dashboard quản lý.

### Quy trình phát hành

GitHub Actions chạy CI và triển khai bản mã đã xác minh lên staging. Bản production được triển khai từ version tag và phải có kết quả xác minh staging của cùng phiên bản mã. Quy trình triển khai bao gồm migration cơ sở dữ liệu và kiểm tra tình trạng dịch vụ; GitHub Release được tạo sau khi nghiệm thu production.

```text
Thay đổi mã → CI → Xác minh staging → Version tag
            → Migration và triển khai production → Kiểm tra dịch vụ → Release
```

### Mã nguồn và phạm vi chia sẻ

Repository được giữ riêng tư vì đây là dự án thương mại. Website công khai được liên kết ở tiêu đề; ảnh chụp trang nội bộ và dữ liệu kinh doanh không xuất hiện trong tài liệu. Nội dung giới thiệu phản ánh kiến trúc đã xây dựng và phân biệt tính năng đã phát hành với phần đang phát triển.
