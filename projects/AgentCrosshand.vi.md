# agent-crosshand · [PyPI](https://pypi.org/project/agent-crosshand/) · [Mã nguồn](https://github.com/thai-nhg/agent-crosshand) · [Agensi](https://www.agensi.io/skills/agent-crosshand)

[English](./AgentCrosshand.md) · **Tiếng Việt**

**Bộ công cụ giúp một AI coding agent giao việc cho các agent CLI khác chạy headless, và tự chuyển sang agent khác khi một agent hết quota**

**Trạng thái:** Dự án mã nguồn mở cá nhân, phát hành trên PyPI (bản mới nhất 1.2.0, tháng 12/2026) và trên marketplace skill Agensi.

Một lập trình viên thường trả tiền cho nhiều AI coding agent (Codex, Antigravity, Kiro, Copilot), mỗi cái có quota riêng. Kit này cho agent chính, thường là Claude Code, gửi một brief ngắn tới công cụ dòng lệnh của agent khác và chỉ nhận lại câu trả lời. Worker mặc định chỉ được đọc, và ngữ cảnh dùng chung nằm trong file của dự án (`AGENTS.md`, `.handoff/STATE.md`), không nằm trong phiên chat. Khi một worker hết quota hoặc chưa đăng nhập, kit chuyển sang agent kế tiếp và báo cho nó biết agent trước đã làm được gì. Trên Windows, các agent còn có thể vào chung một phòng: mỗi agent chạy trong cửa sổ terminal riêng và nhắn cho nhau để cùng làm một mục tiêu.

### Demo

![Claude Code gọi delegate.py, codex hết quota, agy trả lời](../assets/AgentCrosshand/demo-terminal.gif)

*Claude Code giao một việc review cho agent khác: codex hết quota nên lệnh chuyển sang agy, và Claude kiểm lại các phát hiện trước khi báo cáo.*

![Phòng: Claude Code mở kiro và agy, panel hiện sơ đồ và tin nhắn](../assets/AgentCrosshand/demo-panel.gif)

*Một phòng: kiro và agy cùng làm một mục tiêu trong cửa sổ terminal riêng, còn panel trên máy hiện ai đang làm việc và họ nhắn gì cho nhau.*

Cả hai demo là mô phỏng: terminal và câu trả lời của agent được dựng sẵn; output của `delegate.py` và panel là thật.

### Tổng quan

| | |
|---|---|
| **Nhóm** | Dự án cá nhân |
| **Là gì** | Một công cụ dòng lệnh Python mà agent chính gọi qua shell, một phòng cho các agent trao đổi với nhau, một lệnh rà agent, một trang web chạy trên máy, và các file vai trò, workflow bằng Markdown |
| **Worker** | Codex, Antigravity `agy`, Kiro, Copilot, hoặc agent dòng lệnh bất kỳ người dùng tự thêm |
| **Agent chính** | Claude Code (lệnh `/ach-*`), Codex (`$ach`), Antigravity (`/ach`) |
| **Công cụ** | Chỉ dùng thư viện chuẩn của Python (không có dependency), `uv`, `unittest` (154 test, không gọi agent thật), HTML/CSS/JS thuần cho panel |
| **Phát hành** | GitHub Actions chạy test trên Ubuntu và Windows mỗi lần push; tag phiên bản publish lên PyPI bằng Trusted Publishing và tạo GitHub Release |

### Kit làm được gì

| Mảng | Khả năng |
|---|---|
| **Giao việc** | `delegate.py <agent> "<brief>"` chạy CLI của worker ở chế độ headless, chỉ in câu trả lời và mã phiên, nên agent chính tốn ít token. `--session` hỏi tiếp trong cùng cuộc trò chuyện; `--role` chỉ worker tới một file vai trò (reviewer, architecture, testing, …). |
| **Chọn agent** | `auto` chọn agent theo tier của vai trò (`deep` hoặc `standard`), dựa trên danh sách ưu tiên lưu theo từng máy, vì mỗi máy có công cụ và gói đăng ký khác nhau. |
| **Chuyển agent** | Lỗi được chia thành hết quota, chưa đăng nhập, thiếu công cụ, brief mà công cụ không nhận được, lỗi tạm và lỗi nghiêm trọng. Trừ loại cuối, tất cả đều chuyển sang agent kế; giờ reset trong thông báo quota ("try again in 2h") giữ agent đó ở cuối danh sách tới lúc đó. Một circuit breaker cho nghỉ agent cứ lỗi liên tiếp. |
| **Bàn giao** | Brief của agent kế nói agent trước đã làm gì và sửa file nào; với `--write`, các file đó được giữ hoặc trả về như cũ. Exit code 5 báo cho agent chính biết không còn worker nào. |
| **An toàn** | Worker chỉ đọc trừ khi có `--write`, và mỗi lúc chỉ một worker được ghi (file khoá). Brief không bao giờ được ghi log, file trông giống secret bị loại khỏi `--diff`, và `--gate` đọc lệnh test từ file của dự án, không bao giờ từ tham số. |
| **Kiểm tra** | `--gate` chạy test của dự án sau khi ghi; `--review` để một agent khác review thay đổi ở chế độ chỉ đọc, không bao giờ là agent vừa ghi. Exit code 6 báo rằng review đã không diễn ra. |
| **Phê duyệt** | Worker cần duyệt một tool hay cần hỏi lại thì dừng với `needs: …` (exit code 4); agent chính tự duyệt tool chỉ đọc, hỏi người dùng với phần còn lại, rồi tiếp tục phiên. |
| **Phòng** | `room.py` (Windows; hiện hỗ trợ Kiro và Antigravity) mở mỗi agent trong một cửa sổ terminal thật. Các agent nhắn cho nhau, một agent dẫn dắt báo kết quả, và người dùng cũng nhắn được cho họ. Agent chỉ đọc, trừ một agent được chỉ định ghi, và câu hỏi xin quyền luôn do người dùng trả lời. |
| **Panel** | `probe.py` tìm các agent đã cài và model của chúng mà không gọi AI. Một trang trên máy hiện sơ đồ các agent đang chạy, phòng đang mở cùng tin nhắn, danh sách ưu tiên, agent tự thêm và nhật ký các lần gọi, bằng tiếng Việt hoặc tiếng Anh. |

### Đóng góp chính

- Thiết kế và viết toàn bộ kit: khoảng 4.300 dòng Python và 1.500 dòng quy tắc vai trò, workflow, không dùng gì ngoài thư viện chuẩn của Python.
- Viết một adapter cho mỗi agent CLI: cờ chỉ đọc và cờ ghi, tiếp tục phiên, mức suy luận, duyệt tool, và bộ đọc output JSON, token và lỗi của nó.
- Xây logic chuyển agent: phân loại lỗi, đọc giờ reset từ thông báo quota, ghi chú bàn giao cho agent kế, giữ hoặc trả lại file ghi dở, và circuit breaker, tất cả tính từ một file log JSON Lines duy nhất.
- Xây phòng cho agent: một hub gõ vào cửa sổ terminal thật, một MCP server nhỏ để các agent nhắn cho nhau, giới hạn số tin nhắn, và ghi chú chung cho các phòng sau đọc lại.
- Audit cả kit và sửa 18 lỗi, mỗi lỗi có một test fail trước khi sửa. Phần lớn là cách gọi chương trình khác trên Windows: brief bị cắt ở chỗ xuống dòng, worker vẫn chạy sau khi hết giờ.
- Xây panel trên `http.server` của Python với sơ đồ worker bằng SVG, và bảo vệ nó như một server cục bộ: chỉ nghe ở `127.0.0.1`, cần token ngẫu nhiên, kiểm header `Host` và `Origin` để chặn DNS rebinding và request cross-site.
- Đóng gói kit thành uv tool (`agent-crosshand install | upgrade | version`), giữ nguyên bố cục repo trong wheel, tự chép lại vào dự án khi tool có bản mới, và xử lý việc Windows khoá chương trình đang chạy khi nâng cấp.
- Dựng CI trên Ubuntu và Windows, và workflow phát hành kiểm tag khớp `pyproject.toml`, chạy thử wheel, rồi publish lên PyPI bằng Trusted Publishing (không lưu token).
- Cải tiến kit từ khi dùng trên dự án thật: bắt buộc câu trả lời của worker có bằng chứng `file:line`, quy tắc phải báo khi bỏ qua một bước workflow, và luồng rút gọn cho tính năng nhỏ.

### Kiến trúc

```mermaid
flowchart LR
    Main[Agent chính<br/>Claude Code, Codex, agy] -->|shell: uv run| Del[delegate.py]
    Del -->|subprocess| Workers[Worker CLI<br/>codex, agy, kiro, copilot, custom]
    Del -->|đọc| Cfg[~/.agent-crosshand/agents.json<br/>theo máy]
    Del -->|ghi| Handoff[.handoff/<br/>log, khoá, worker đang chạy]
    Main -->|shell: uv run| Room[room.py<br/>Windows]
    Room -->|cửa sổ terminal| Talk[kiro, agy<br/>nhắn cho nhau]
    Room -->|ghi| Handoff
    Probe[probe.py] -->|ghi model| Cfg
    Panel[panel.py<br/>127.0.0.1] -->|sửa ưu tiên| Cfg
    Panel -->|đọc| Handoff
```

Kit không có server hay model riêng. Cài kit là chép sáu script Python, các file vai trò và các lệnh `/ach-*` vào thư mục `.claude/` của dự án. Agent chính gọi `delegate.py` như mọi lệnh shell khác, và script khởi chạy CLI của worker như một subprocess. Riêng `room.py` mở cửa sổ terminal thật. Thiết lập phụ thuộc vào máy (agent đã cài, model, danh sách ưu tiên) nằm trong thư mục home của người dùng; mọi thứ phụ thuộc vào dự án (nhật ký gọi, khoá ghi, worker đang chạy, tin nhắn trong phòng) nằm trong thư mục `.handoff/` đã được git-ignore.

### Quy trình phát hành

```text
Mỗi lần push → GitHub Actions trên Ubuntu và Windows: unit test → build wheel → cài như tool → cài kit vào một dự án rỗng
Tag phiên bản (vX.Y.Z) → tag khớp pyproject.toml → test và cài thử → uv publish (Trusted Publishing) → GitHub Release
Dự án đã cài → tối đa mỗi giờ một lần: chép lại kit khi uv tool có bản mới hơn
```

### Phạm vi và giới hạn

- Kit gọi CLI riêng của từng agent, nên phụ thuộc vào cờ và định dạng output của chúng; một bản cập nhật CLI có thể làm hỏng adapter.
- Việc duyệt tool MCP mới được kiểm chứng thật trên Antigravity và Kiro; Codex và Copilot chưa thử được. Copilot không dùng được với `--write`.
- Phòng chỉ chạy trên Windows, với Kiro và Antigravity. Phòng nhận ra ô nhập liệu theo cách từng công cụ vẽ nó, nên một bản cập nhật có thể làm hỏng phần này.
- Agent tự thêm chỉ trả về văn bản (không có token hay phiên), và kit không kiểm chứng được chế độ chỉ đọc của chúng có thật sự chỉ đọc hay không.
- Test phủ logic của kit bằng CLI giả; worker làm theo vai trò tốt tới đâu phụ thuộc vào model.
