# Hi there 👋

<p align="center">
  <b>English</b> · <a href="./README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="mailto:thainhg.info@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/hoang-gia-thai-nguyen">LinkedIn</a> · <a href="https://github.com/GiaThai2310">GitHub</a>
</p>

## Featured projects

### VinFastHappy · [Live website](https://vinfasthappy.com) · [Details](./projects/VinFastHappy.md)

A commercial website and internal operations platform for a VinFast electric vehicle business. Sole developer, building the whole system end to end: requirements and system design, public pages and staff workspaces in Next.js, ASP.NET Core APIs and PostgreSQL data models, access control and privacy features, a website insights dashboard with Google Analytics 4 and Search Console, automated tests, and the CI/CD pipeline that ships it to staging and production. *Private commercial source code.*

`ASP.NET Core` · `Next.js` · `PostgreSQL` · `Docker` · `Railway` · `Cloudflare`

### ContractGuard · [Demo video](https://drive.google.com/file/d/1lg5atzxpuwyemHnPLXWfl-BEFVZmqUXI/view?usp=sharing) · [Source code](https://github.com/ContractGuard-Team/ContractGuard) · [Details](./projects/ContractGuard.md)

An AI contract risk review web app built during the AWS First Cloud AI Journey internship. Users upload a PDF or DOCX contract, see risks in seven areas highlighted on the clauses themselves, and ask an assistant questions that come back with clause citations. Sole software engineer on the team: wrote the requirements and system design, built the C# backend and React frontend, defined the data contract with the AI team's Python worker, and deployed the system on AWS with CDK.

`ASP.NET Core` · `React` · `PostgreSQL` · `AWS CDK` · `ECS Fargate` · `SQS` · `CloudFront`

### Requirements Documentation Kit · [npm](https://www.npmjs.com/package/requirements-documentation-kit) · [Source code](https://github.com/thai-nhg/Requirements-Documentation-Kit) · [Details](./projects/RequirementsDocumentationKit.md)

An open-source kit that guides an AI coding agent (Claude Code, Codex, Antigravity) from a raw idea to a reviewed set of requirements documents: BRS/BRD, StRS/PRD, SRS, and an optional backlog and release plan, based on ISO/IEC/IEEE 29148 and EARS. The agent interviews the user, asks instead of guessing, and never approves its own work. Wrote the agent rules and templates, the agent skills, and a dependency-free Node.js tool that installs the kit, checks requirement IDs, and opens a local reader, and set up npm publishing through GitHub Actions.

`Node.js` · `npm` · `ISO/IEC/IEEE 29148` · `EARS` · `AI agents`

### agent-crosshand · [PyPI](https://pypi.org/project/agent-crosshand/) · [Source code](https://github.com/thai-nhg/agent-crosshand) · [Details](./projects/AgentCrosshand.md)

An open-source kit that lets one AI coding agent (Claude Code, Codex, Antigravity) hand work to other agent CLIs running headless: Codex, Antigravity, Kiro, Copilot, or a CLI the user adds. Workers are read-only by default and print only their answer; when one runs out of quota or is not logged in, the kit moves on to the next agent and tells it what the failed one already did. On Windows, agents can also message each other in a shared room, each in its own terminal window. Wrote the dependency-free Python tool, one adapter per agent CLI, the fallback logic, and a local panel to watch workers and reorder agents, and set up PyPI publishing through GitHub Actions.

`Python` · `uv` · `PyPI` · `AI agents`

### NexPark · [Website](https://www.nexpark.id.vn/) · [Source code](https://github.com/Parking-Management-Team) · [Details](./projects/NexPark.md)

An academic team project for parking reservations and gate operations. Led the check-in/check-out backend flow, connected it to bookings, spaces, cards, and payments, and contributed documentation and basic demo screens.

`ASP.NET Core` · `Next.js` · `PostgreSQL` · `Docker`

## Technologies

**Backend & data:** C#, Python, ASP.NET Core, Entity Framework Core, PostgreSQL

**Frontend:** Next.js, React, React Router, TypeScript

**Cloud & delivery:** AWS (CDK, ECS Fargate, S3, SQS, CloudFront, SES, EC2, etc), Docker, Railway, Cloudflare, GitHub Actions, Git

**Testing:** xUnit, Vitest, Playwright
