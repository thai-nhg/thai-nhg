# Xin chào 👋

<p align="center">
  <a href="./README.md">English</a> · <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="mailto:thainhg.info@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/hoang-gia-thai-nguyen">LinkedIn</a> · <a href="https://github.com/GiaThai2310">GitHub</a>
</p>

## Dự án nổi bật

### VinFastHappy · [Website thực tế](https://vinfasthappy.com) · [Chi tiết](./projects/VinFastHappy.vi.md)

Website thương mại và nền tảng vận hành nội bộ cho một doanh nghiệp kinh doanh xe điện VinFast. Một mình phát triển toàn bộ hệ thống từ đầu đến cuối: phân tích yêu cầu và thiết kế hệ thống, giao diện công khai và trang dành cho nhân sự bằng Next.js, API ASP.NET Core và dữ liệu PostgreSQL, phân quyền và các tính năng về dữ liệu cá nhân, dashboard hiệu quả website với Google Analytics 4 và Search Console, test tự động, và quy trình CI/CD đưa ứng dụng lên staging và production. *Mã nguồn thương mại riêng tư.*

`ASP.NET Core` · `Next.js` · `PostgreSQL` · `Docker` · `Railway` · `Cloudflare`

### ContractGuard · [Video demo](https://drive.google.com/file/d/1lg5atzxpuwyemHnPLXWfl-BEFVZmqUXI/view?usp=sharing) · [Mã nguồn](https://github.com/ContractGuard-Team/ContractGuard) · [Chi tiết](./projects/ContractGuard.vi.md)

Web app AI thẩm định rủi ro hợp đồng, làm trong kỳ thực tập AWS First Cloud AI Journey. Người dùng tải hợp đồng PDF hoặc DOCX lên, xem rủi ro thuộc bảy nhóm được tô ngay trên điều khoản, và hỏi trợ lý AI để nhận câu trả lời kèm dẫn chiếu điều khoản. Là kỹ sư phần mềm duy nhất của nhóm: viết yêu cầu và thiết kế hệ thống, làm backend C# và frontend React, định nghĩa hợp đồng dữ liệu với worker Python của nhóm AI, và triển khai hệ thống lên AWS bằng CDK.

`ASP.NET Core` · `React` · `PostgreSQL` · `AWS CDK` · `ECS Fargate` · `SQS` · `CloudFront`

### Requirements Documentation Kit · [npm](https://www.npmjs.com/package/requirements-documentation-kit) · [Mã nguồn](https://github.com/thai-nhg/Requirements-Documentation-Kit) · [Chi tiết](./projects/RequirementsDocumentationKit.vi.md)

Bộ công cụ mã nguồn mở dẫn AI coding agent (Claude Code, Codex, Antigravity) đi từ một ý tưởng thô tới bộ tài liệu yêu cầu đã được review: BRS/BRD, StRS/PRD, SRS, và backlog, release plan nếu cần, dựa trên ISO/IEC/IEEE 29148 và EARS. Agent phỏng vấn người dùng, hỏi lại thay vì đoán, và không tự duyệt kết quả của mình. Viết quy tắc và template cho agent, các skill cho agent, và một công cụ Node.js không dùng dependency để cài kit, kiểm tra mã yêu cầu và mở trang đọc trên máy, rồi phát hành lên npm qua GitHub Actions.

`Node.js` · `npm` · `ISO/IEC/IEEE 29148` · `EARS` · `AI agents`

### agent-crosshand · [PyPI](https://pypi.org/project/agent-crosshand/) · [Mã nguồn](https://github.com/thai-nhg/agent-crosshand) · [Chi tiết](./projects/AgentCrosshand.vi.md)

Bộ công cụ mã nguồn mở cho một AI coding agent (Claude Code, Codex, Antigravity) giao việc cho các agent CLI khác chạy headless: Codex, Antigravity, Kiro, Copilot, hoặc CLI người dùng tự thêm. Worker mặc định chỉ được đọc và chỉ in câu trả lời; khi một agent hết quota hoặc chưa đăng nhập, kit chuyển sang agent kế và báo cho nó biết agent trước đã làm được gì. Trên Windows, các agent còn nhắn cho nhau trong một phòng chung, mỗi agent một cửa sổ terminal. Viết công cụ Python không dùng dependency, một adapter cho mỗi agent CLI, logic chuyển agent, và một panel chạy trên máy để theo dõi worker và sắp xếp thứ tự agent, rồi phát hành lên PyPI qua GitHub Actions.

`Python` · `uv` · `PyPI` · `AI agents`

### NexPark · [Website](https://www.nexpark.id.vn/) · [Mã nguồn](https://github.com/Parking-Management-Team) · [Chi tiết](./projects/NexPark.vi.md)

Dự án học thuật theo nhóm về đặt chỗ và vận hành bãi đỗ xe. Phụ trách chính backend luồng check-in/check-out, kết nối dữ liệu đặt chỗ, vị trí đỗ, thẻ và thanh toán; đồng thời đóng góp tài liệu và giao diện demo cơ bản.

`ASP.NET Core` · `Next.js` · `PostgreSQL` · `Docker`

## Công nghệ

**Backend và dữ liệu:** C#, Python, ASP.NET Core, Entity Framework Core, PostgreSQL

**Frontend:** Next.js, React, React Router, TypeScript

**Cloud và triển khai:** AWS (CDK, ECS Fargate, S3, SQS, CloudFront, SES, EC2, etc), Docker, Railway, Cloudflare, GitHub Actions, Git

**Kiểm thử:** xUnit, Vitest, Playwright
