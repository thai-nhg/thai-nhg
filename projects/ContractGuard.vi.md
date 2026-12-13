# ContractGuard · [Mã nguồn](https://github.com/ContractGuard-Team/ContractGuard)

[English](./ContractGuard.md) · **Tiếng Việt**

**AI thẩm định rủi ro hợp đồng cho doanh nghiệp vừa và nhỏ Việt Nam**

**Trạng thái:** Dự án nhóm trong kỳ thực tập AWS First Cloud AI Journey, demo tháng 12/2026. Chạy trên môi trường staging, chưa phát hành production.

Doanh nghiệp nhỏ thường ký hợp đồng 20–50 trang mà không có bộ phận pháp chế. ContractGuard đọc hợp đồng PDF hoặc DOCX, tách thành từng điều khoản và chỉ ra rủi ro ở bảy nhóm: pháp lý, tài chính, vận hành, tuân thủ, an ninh mạng, dữ liệu cá nhân và bên thứ ba. Mỗi rủi ro có lý do, đề xuất sửa và trỏ đúng điều khoản gốc. Hợp đồng còn được chấm điểm rủi ro 0–100, và trợ lý AI trả lời câu hỏi về hợp đồng kèm dẫn chiếu điều khoản.

### Demo

[▶ Xem video demo (6 phút, phụ đề tiếng Việt)](https://drive.google.com/file/d/1lg5atzxpuwyemHnPLXWfl-BEFVZmqUXI/view?usp=sharing)

Video đi qua các bước: đăng ký, tổ chức, tải hợp đồng lên, tiến độ phân tích, kết quả, hợp đồng được tô màu, trợ lý AI, phiên bản, xuất báo cáo, duyệt hợp đồng và quản lý thành viên.

### Tổng quan

| | |
|---|---|
| **Nhóm** | 1 kỹ sư phần mềm, 3 kỹ sư AI, 1 thành viên an toàn thông tin |
| **Vai trò** | Kỹ sư phần mềm duy nhất của nhóm: yêu cầu và thiết kế hệ thống, toàn bộ web app (backend và frontend), hạ tầng AWS, CI/CD, hợp đồng dữ liệu với worker AI |
| **Frontend** | React 19, React Router 8 (framework mode, build tĩnh), TypeScript, Vite, Tailwind CSS, react-pdf, docx-preview |
| **Backend** | .NET 10, ASP.NET Core minimal API, ASP.NET Core Identity, Entity Framework Core, QuestPDF, Open XML SDK, kiểm tra JSON Schema |
| **Dữ liệu** | PostgreSQL + pgvector trên Supabase; local dùng Postgres trong Docker |
| **AWS** | CDK bằng C#: CloudFront, S3, ALB nội bộ, ECS Fargate (ARM64), SQS, SES, Secrets Manager, CloudWatch, IAM role với GitHub OIDC |
| **AI (do nhóm AI làm)** | Worker Python chạy Docker trên EC2: LangGraph với ba agent, tra cứu pháp luật qua MCP và RAG |
| **Kiểm thử** | xUnit (unit và integration với Testcontainers), Vitest, Playwright end-to-end |

### Ứng dụng làm được gì

| Nhóm | Chức năng |
|---|---|
| **Tài khoản** | Đăng ký email có xác minh, đăng nhập Google, đặt lại mật khẩu, trang hồ sơ chọn ngôn ngữ kết quả AI. |
| **Không gian làm việc** | Không gian cá nhân và tổ chức với vai trò Owner, Member; mời qua email, chia sẻ hợp đồng, nhật ký thao tác. |
| **Hợp đồng** | Tải PDF/DOCX tối đa 20 MB và 100 trang (loại file kiểm tra theo nội dung), khai báo ngữ cảnh (mình là bên nào, loại hợp đồng, có dữ liệu cá nhân không), thư viện có tìm kiếm và bộ lọc, trạng thái duyệt, thùng rác 30 ngày, đổi tên. |
| **Phân tích** | Chạy nền, hiện tiến độ từng bước. Có thể dừng rồi chạy lại. Lưu ngữ cảnh không tự chạy phân tích. |
| **Kết quả** | Điểm rủi ro, rủi ro theo nhóm, danh sách rủi ro theo mức độ, checklist, văn bản gốc tô màu điều khoản rủi ro (cả PDF và DOCX). |
| **Phiên bản** | Tải bản sửa thành phiên bản mới, so sánh hai phiên bản, xóa và khôi phục phiên bản. |
| **Trợ lý AI** | Hỏi đáp theo từng hợp đồng, câu trả lời dẫn chiếu điều khoản, có câu hỏi gợi ý và lưu lịch sử. |
| **Báo cáo** | Xuất báo cáo rủi ro ra PDF hoặc DOCX, cùng nội dung. |

### Đóng góp chính

- Viết tài liệu yêu cầu (PRD, SRS) và các phiếu quyết định thiết kế hệ thống. Sau khi chốt baseline, mọi thay đổi đều đi qua change request.
- Thiết kế backend dạng modular monolith bằng C# (Domain, Application, Infrastructure, API), là nơi duy nhất ghi dữ liệu nghiệp vụ. Worker AI không chạm database.
- Định nghĩa hợp đồng dữ liệu giữa backend và AI bằng JSON Schema dùng chung. Message chỉ mang ID và S3 key; backend kiểm tra mọi kết quả trước khi lưu.
- Xây máy trạng thái phân tích ở C#: chịu được message trùng và đến muộn, xử lý lệnh dừng và lỗi từ worker, tự đánh thất bại sau 10 phút nếu không có worker nhận việc.
- Làm frontend React: thư viện hợp đồng, viewer PDF và DOCX tô sáng điều khoản, dashboard kết quả, trợ lý AI, so sánh phiên bản, quản lý tổ chức.
- Viết hạ tầng AWS bằng CDK (C#). API chạy trên Fargate sau ALB nội bộ mà chỉ CloudFront gọi được, không dùng NAT Gateway; stack chỉ bật quanh buổi demo để tiết kiệm chi phí.
- Dựng CI cho backend, frontend, end-to-end và kiểm tra bảo mật; workflow deploy chạy tay, đăng nhập AWS bằng GitHub OIDC thay cho access key.

### Kiến trúc

![Kiến trúc ContractGuard](../assets/ContractGuard/architecture.png)

*File gốc chỉnh sửa được: [architecture.drawio](../assets/ContractGuard/architecture.drawio)*

```mermaid
flowchart LR
    User[Trình duyệt] --> CF[CloudFront]
    CF -->|/*| SPA[S3: React app]
    CF -->|/api/*| ALB[ALB nội bộ] --> API[API ASP.NET Core<br/>ECS Fargate]
    API --> DB[(Supabase PostgreSQL)]
    API --> S3[S3: hợp đồng và kết quả]
    API -->|yêu cầu, chat, hủy| SQS[Hàng đợi SQS]
    SQS --> Worker[Worker AI<br/>tài khoản nhóm AI]
    Worker -->|tiến độ, kết quả| SQS
    Worker --> S3
```

Trình duyệt đi qua một domain CloudFront duy nhất. Hợp đồng được tải thẳng lên S3 bằng URL ký sẵn. Khi phân tích, API ghi yêu cầu lên S3 và gửi message vào SQS. Worker AI chạy ở một tài khoản AWS khác, trong subnet riêng chỉ ra Internet qua proxy. Worker đọc hợp đồng, chạy các agent, ghi kết quả lên S3 và báo tiến độ, kết quả qua SQS. API kiểm tra kết quả theo schema rồi mới lưu vào PostgreSQL.

### Môi trường và triển khai

| Môi trường | Cách chạy |
|---|---|
| **Local** | Docker Compose với Postgres, LocalStack (S3, SQS), Mailpit |
| **Staging (Railway)** | Web và API trên Railway, dùng chung S3 và SQS dev trên AWS |
| **Staging (AWS)** | Stack CDK ở trên, deploy bằng workflow GitHub Actions chạy tay, chỉ bật quanh buổi showcase |

```text
Pull request → CI (backend, frontend, e2e, bảo mật) → merge
            → migration database → deploy chạy tay (Railway hoặc AWS) → health check
```

### Phạm vi và giới hạn

- Worker AI (xử lý tài liệu, agent, kho pháp luật) do nhóm AI làm, nằm ở repo riêng. Case study này mô tả phần kỹ thuật phần mềm.
- Không đọc bản scan (không OCR). Giao diện tiếng Việt; kết quả AI và báo cáo có thể bằng tiếng Anh.
- Chưa dựng production thật (domain riêng, email production, database riêng).
