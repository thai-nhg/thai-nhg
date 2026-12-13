# Requirements Documentation Kit · [npm](https://www.npmjs.com/package/requirements-documentation-kit) · [Mã nguồn](https://github.com/thai-nhg/Requirements-Documentation-Kit) · [Agensi](https://www.agensi.io/skills/requirements-documentation-kit)

[English](./RequirementsDocumentationKit.md) · **Tiếng Việt**

**Bộ công cụ dựa trên chuẩn, dẫn AI coding agent đi từ một ý tưởng thô tới bộ tài liệu yêu cầu đã được review**

**Trạng thái:** Dự án mã nguồn mở cá nhân, phát hành trên npm (bản mới nhất 2.2.0, tháng 12/2026) và trên marketplace skill Agensi.

Viết yêu cầu tốt thường cần một business analyst. Kit này biến công việc đó thành các quy tắc để AI agent của chính người dùng (Claude Code, Codex hoặc Antigravity) làm theo. Agent phỏng vấn người dùng, mỗi lượt vài câu, viết các tài liệu người dùng đã chọn rồi tự kiểm tra. Gặp chỗ chưa rõ, agent hỏi lại thay vì đoán, không bao giờ bịa ngày, ước lượng hay giá, và không tự duyệt kết quả của mình. Kit dừng ở mức yêu cầu: không làm wireframe, API contract hay database schema.

### Demo

![/rdk quét một app tiệm bánh mẫu, hỏi ba câu rồi viết những tài liệu đầu tiên](../assets/RequirementsDocumentationKit/demo.gif)

*`/rdk` trên một dự án mẫu: đọc biên bản họp và code, hỏi những gì không tự biết được, rồi viết trạng thái dự án, BRD và phiếu câu hỏi mở.*

![Trang đọc trên máy hiển thị cùng bộ tài liệu](../assets/RequirementsDocumentationKit/demo-panel.gif)

*Cùng bộ tài liệu đó trong trang đọc trên máy: danh sách tài liệu, mục lục, tìm kiếm, và mã yêu cầu bấm được.*

### Tổng quan

| | |
|---|---|
| **Nhóm** | Dự án cá nhân |
| **Là gì** | Quy tắc cho agent và template tài liệu bằng Markdown, sáu skill cho agent, và một công cụ dòng lệnh Node.js nhỏ |
| **Tài liệu** | BRS và/hoặc BRD, StRS và/hoặc PRD (Lean hoặc Standard), SRS, và Product Backlog, Release Plan nếu cần |
| **Cơ sở** | ISO/IEC/IEEE 29148:2018, EARS, ISO/IEC 25010:2023, ISO/IEC 29100, IIBA BABOK v3, Scrum Guide 2020, MoSCoW |
| **Agent** | Claude Code và Antigravity (`/rdk`), Codex (`$rdk`) |
| **Công cụ** | Chỉ dùng thư viện chuẩn của Node.js (không có dependency npm), `node:test`, HTML/CSS/JS thuần cho trang đọc |
| **Phát hành** | GitHub Actions publish lên npm kèm provenance mỗi khi có tag phiên bản; GIF demo quay bằng VHS và Playwright |

### Kit làm được gì

| Mảng | Khả năng |
|---|---|
| **Quy trình** | Bảy giai đoạn, từ thiết lập dự án tới lập kế hoạch giao hàng. Mỗi giai đoạn kết thúc bằng một cổng mà chỉ người dùng (hoặc người duyệt theo profile) mới cho qua. Giai đoạn hiện tại được lưu trong file trạng thái, nên phiên sau làm tiếp được. |
| **Điều chỉnh độ sâu** | Ba thiết lập độc lập: profile dự án (cá nhân, nhóm, doanh nghiệp), tier (từ MVP tới lớn), và mức rigor cho từng domain yêu cầu, chọn theo tám yếu tố độ phức tạp. Domain đơn giản viết ngắn; domain có công thức, phân quyền hay nghĩa vụ pháp lý được viết đầy đủ. |
| **Viết yêu cầu** | Mã yêu cầu như `FR-AUTH-001`, câu yêu cầu dạng EARS với "shall", chỉ tiêu chất lượng đo được kèm cách đo, và tiêu chí chấp nhận. Tài liệu viết được bằng tiếng Anh, tiếng Việt hoặc ngôn ngữ khác. |
| **Câu hỏi** | Khi không chắc, agent hỏi kèm các lựa chọn và một khuyến nghị. Mọi câu hỏi mở được gom vào một phiếu trả lời để người dùng điền. |
| **Truy vết** | Mỗi mục chỉ viết một lần và được tham chiếu bằng mã, từ mục tiêu kinh doanh tới nhu cầu, tính năng, yêu cầu, tiêu chí chấp nhận và bản phát hành. |
| **Quản lý thay đổi** | Change request có phân tích ảnh hưởng. "Premise sweep" tìm những đoạn văn vẫn còn nêu một giả định đã bị quyết định sau thay thế. Mục bị bỏ được chuyển vào một danh sách riêng và mã của chúng không bao giờ dùng lại. |
| **Lệnh** | `/rdk` chạy quy trình; `/rdk-status`, `/rdk-validate`, `/rdk-change`, `/rdk-delivery` và `/rdk-view` cho các việc thường gặp khi dự án đang làm dở. |
| **Công cụ** | `npx requirements-documentation-kit` cài hoặc cập nhật kit; `check` tìm mã trùng, mã chưa định nghĩa, mã đã bỏ và mục lục thiếu; `view` mở trang đọc trên máy, tự tải lại khi agent ghi. |

### Đóng góp chính

- Thiết kế và viết toàn bộ kit: khoảng 6.700 dòng quy tắc cho agent, template và hướng dẫn, phủ thu thập yêu cầu, viết SRS, kiểm tra, change request, truy vết và lập kế hoạch giao hàng.
- Gắn mỗi tài liệu với đúng cơ sở của nó và không nói quá: BRS, StRS, SRS theo ISO/IEC/IEEE 29148; BRD, PRD, backlog, release plan dựa trên BABOK, Scrum Guide và thực hành product, không tuyên bố tuân thủ ISO.
- Viết các skill cho agent chỉ để dẫn tới quy tắc, có tự cập nhật mỗi ngày một lần và bước quét dự án chỉ đọc, giúp agent biết mình bắt đầu từ ý tưởng, tài liệu, code hay một dự án đang làm dở.
- Xây bộ cài: cài và cập nhật đi cùng một đường, sao lưu mọi file bị thay, và chỉ được ghi vào một danh sách thư mục cố định, nên tài liệu của người dùng không bao giờ bị đụng.
- Xây `check` và trang đọc trên cùng một bộ quét Markdown chạy được cả trong Node.js lẫn trình duyệt. Trang đọc chỉ nghe ở `127.0.0.1` và chỉ phục vụ file Markdown trong thư mục dự án.
- Tự động hóa phát hành: một tag phiên bản chạy workflow GitHub Actions kiểm tag khớp `package.json`, publish lên npm kèm provenance và tạo GitHub Release.
- Quay demo tái tạo được: bản ghi terminal có kịch bản, phát lại một lượt chạy agent thật trên dự án tiệm bánh mẫu, và bản ghi trang đọc bằng Playwright.

### Kiến trúc

```mermaid
flowchart LR
    Pkg[Gói npm] -->|npx cài / cập nhật| Kit[RDK/<br/>quy tắc và template]
    Pkg --> Skills[Skill cho agent<br/>/rdk và /rdk-*]
    User[Người dùng] --> Agent[AI agent<br/>Claude Code, Codex, Antigravity]
    Agent --> Skills
    Skills --> Kit
    Agent -->|ghi| Docs[ProjectDocuments/<br/>BRD, PRD, SRS, ...]
    CLI[check / view] -->|đọc| Docs
```

Kit không có server, database hay model riêng. Gói npm chép quy tắc vào thư mục `RDK/` trong dự án của người dùng và cài skill vào nơi mỗi agent tìm skill. Skill tìm tới quy tắc và chỉ nạp những file mà việc hiện tại cần. Agent chỉ ghi tài liệu vào thư mục output mà người dùng đã xác nhận. Lệnh `check` và trang đọc đọc các tài liệu đó.

### Quy trình phát hành

```text
Tag phiên bản (v*) → GitHub Actions: tag khớp package.json → npm publish --provenance → GitHub Release
Agent của người dùng → mỗi ngày một lần: npx requirements-documentation-kit@latest update (chỉ file kit, có sao lưu)
```

### Phạm vi và giới hạn

- Chất lượng tài liệu phụ thuộc agent và model người dùng chạy; kit đưa ra quy tắc nhưng không ép được agent tuân theo.
- Bản 2.0 đổi cấu trúc SRS. Dự án viết bằng 1.x không được chuyển tự động.
- Sơ đồ trong trang đọc tải Mermaid từ CDN, nên cần kết nối Internet.
- Test phủ bộ cài, bộ kiểm tra và quyền đọc file của trang đọc; chưa có đánh giá tự động cho tài liệu mà agent viết.
