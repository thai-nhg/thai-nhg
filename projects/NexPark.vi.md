# NexPark (PBMS) · [Website](https://www.nexpark.id.vn/) · [Mã nguồn](https://github.com/Parking-Management-Team)

[English](./NexPark.md) · **Tiếng Việt**

### Giao diện cổng xe

| Xe vào | Xe ra | Cổng kết hợp |
|---|---|---|
| ![Giao diện check-in của nhân viên](../assets/NexPark/Check-inPage.png) | ![Giao diện check-out của nhân viên](../assets/NexPark/Check-outPage.png) | ![Giao diện kết hợp check-in và check-out](../assets/NexPark/CombinedGatePage.png) |

*Ảnh chụp giao diện ở trạng thái chờ, trước khi bật camera hoặc tải phiên gửi xe.*

**Ứng dụng web quản lý bãi đỗ xe cho tài xế và đội ngũ vận hành tòa nhà**

**Trạng thái dự án:** Website công khai đang hoạt động; dự án học thuật có các luồng vận hành để demo.

NexPark là giao diện web của Parking Building Management System (PBMS). Hệ thống kết nối việc đặt chỗ trước với vận hành xe ra/vào, quản lý vị trí đỗ, tính phí và báo cáo. Tài xế có thể quản lý phương tiện và lượt đặt chỗ; nhân viên, quản lý và quản trị viên sử dụng các trang làm việc theo vai trò để vận hành bãi xe.

> Website công khai giới thiệu dự án. Ba ảnh giao diện cổng xe ở đầu tài liệu chỉ cho thấy các trang dành cho nhân viên; chúng không chứng minh một giao dịch đã hoàn tất hoặc đã kết nối barie vật lý.

### Tổng quan dự án

| | |
|---|---|
| **Sản phẩm** | Cổng dành cho tài xế và các trang vận hành bãi xe theo vai trò |
| **Đóng góp của tôi** | Phụ trách chính backend luồng check-in/check-out; viết tài liệu, đề xuất feature và hướng giải quyết có thảo luận cùng nhóm; hỗ trợ các luồng khác và làm UI demo cơ bản |
| **Frontend** | Next.js App Router, React, TypeScript, Tailwind CSS |
| **Backend** | ASP.NET Core (.NET 10), C#, REST API, Entity Framework Core |
| **Dữ liệu** | PostgreSQL; EF Core migrations |
| **Tích hợp** | VNPay Sandbox, đăng nhập Google, email OTP, nhận diện biển số qua Plate Recognizer |
| **Phát triển và kiểm tra** | Docker Compose, GitHub Actions CI, unit test |

### Hệ thống hỗ trợ những gì

| Nhóm chức năng | Khả năng |
|---|---|
| **Tài xế** | Đăng ký hoặc đăng nhập, quản lý phương tiện, xem thông tin bãi đỗ, tạo và quản lý lượt đặt chỗ, xem phiên gửi xe và thanh toán. |
| **Nhân viên cổng** | Check-in/check-out, tra cứu booking, phân bổ chỗ đỗ, quản lý thẻ và ghi nhận sự cố như mất thẻ. Camera/OCR hỗ trợ nhập biển số; vẫn có thể nhập thủ công. |
| **Quản lý và quản trị** | Quản lý tòa nhà, tầng, khu vực, vị trí đỗ, loại xe, chính sách giá, tài khoản, danh sách đen và cấu hình; theo dõi dashboard vận hành và doanh thu. |
| **Quy tắc cốt lõi** | Kiểm tra sức chứa và trùng lịch đặt chỗ, theo dõi trạng thái vị trí đỗ, tính phí, áp dụng thời gian ân hạn và tiền phạt, xử lý thanh toán tiền mặt hoặc VNPay Sandbox. |

Vé tháng mới có một phần cấu trúc dữ liệu và mã nguồn, **chưa phải luồng người dùng hoàn chỉnh từ đầu đến cuối**. Bản demo chưa điều khiển barie vật lý. Một số API vẫn cần hoàn thiện phân quyền và đồng bộ hợp đồng với frontend trước khi dùng trong production.

### Công việc tôi thực hiện

- Phụ trách chính backend của luồng xe vào/ra: API và tầng nghiệp vụ ghi nhận check-in, quản lý phiên gửi xe đang hoạt động và xử lý check-out.
- Kết nối luồng này với dữ liệu booking, phương tiện, vị trí đỗ, thẻ và thanh toán để trình diễn quy trình tại cổng từ đầu đến cuối.
- Viết tài liệu dự án, đề xuất feature và hướng giải quyết, sau đó hoàn thiện qua thảo luận với các thành viên. Các quyết định cuối cùng là kết quả làm việc chung của nhóm.
- Hỗ trợ những luồng backend khác và làm các màn hình Next.js, kết nối API ở mức cơ bản để kiểm tra và demo backend.

### Kiến trúc

```mermaid
flowchart LR
    Users[Tài xế và đội ngũ bãi xe] --> Web[Ứng dụng Next.js]
    Web --> API[REST API ASP.NET Core]
    API --> App[Tầng nghiệp vụ và quy tắc domain]
    App --> Data[Repository EF Core]
    Data --> DB[(PostgreSQL)]
    App --> External[VNPay Sandbox / Google / Email / OCR]
```

Frontend tổ chức màn hình theo tính năng và gọi API qua một client dùng chung. Backend tách controller HTTP, tầng ứng dụng, logic domain và tầng hạ tầng. PostgreSQL lưu booking, phiên gửi xe, thanh toán, vị trí đỗ và dữ liệu liên quan. Các tác vụ nền xử lý những việc theo thời gian như booking hết hạn.

### Quy trình phát triển và kiểm tra

Hai codebase có Dockerfile và cấu hình Docker Compose để chạy web cùng API. GitHub Actions được cấu hình để build hai ứng dụng, kiểm tra frontend và chạy unit test backend. Website công khai có tại liên kết ở tiêu đề; repository chưa thiết lập quy trình tự động triển khai production.

```text
Thay đổi mã -> GitHub Actions kiểm tra -> Demo local/container
```

### Mã nguồn và phạm vi chia sẻ

Hai repository web và API đều công khai trong [tổ chức GitHub Parking-Management-Team](https://github.com/Parking-Management-Team). Có thể truy cập website và xem trực tiếp ba ảnh giao diện cổng xe. Các chức năng trên được đối chiếu với mã nguồn; những luồng chưa hoàn chỉnh đã được ghi rõ.
