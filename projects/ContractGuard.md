# ContractGuard · [Source code](https://github.com/ContractGuard-Team/ContractGuard)

**English** · [Tiếng Việt](./ContractGuard.vi.md)

**AI contract risk review for Vietnamese small and medium businesses**

**Project status:** Internship team project (AWS First Cloud AI Journey), demonstrated in December 2026. It ran on a staging environment, with no production release.

Small businesses often sign 20–50 page contracts without a legal team. ContractGuard reads a PDF or DOCX contract, splits it into clauses, and flags risks in seven areas: legal, financial, operational, compliance, cybersecurity, privacy, and third-party. Each risk has a reason, a suggested fix, and a link to the exact clause. The contract also gets a 0–100 risk score, and an assistant answers questions about it with citations to its clauses.

### Demo

[▶ Watch the demo video (6 minutes, Vietnamese subtitles)](https://drive.google.com/file/d/1lg5atzxpuwyemHnPLXWfl-BEFVZmqUXI/view?usp=sharing)

The video walks through sign-up, organizations, upload, analysis progress, results, the highlighted contract, the assistant, versions, report export, approval, and member management.

### Project at a glance

| | |
|---|---|
| **Team** | 1 software engineer, 3 AI engineers, 1 information security member |
| **Role** | The team's only software engineer: requirements and system design, the whole web application (backend and frontend), AWS infrastructure, CI/CD, and the data contract with the AI worker |
| **Frontend** | React 19, React Router 8 (framework mode, static build), TypeScript, Vite, Tailwind CSS, react-pdf, docx-preview |
| **Backend** | .NET 10, ASP.NET Core minimal APIs, ASP.NET Core Identity, Entity Framework Core, QuestPDF, Open XML SDK, JSON Schema validation |
| **Data** | PostgreSQL with pgvector on Supabase; Docker Postgres locally |
| **AWS** | CDK in C#: CloudFront, S3, internal ALB, ECS Fargate (ARM64), SQS, SES, Secrets Manager, CloudWatch, IAM roles with GitHub OIDC |
| **AI (built by the AI team)** | Python worker on EC2 in Docker: LangGraph with three agents, legal lookup through MCP and RAG |
| **Testing** | xUnit unit and integration tests (Testcontainers), Vitest, Playwright end-to-end tests |

### What the application does

| Area | Capabilities |
|---|---|
| **Accounts** | Email sign-up with verification, Google sign-in, password reset, and a profile page with the language for AI results. |
| **Workspaces** | A personal workspace plus organizations with Owner and Member roles, email invitations, contract sharing, and an audit log. |
| **Contracts** | PDF/DOCX upload up to 20 MB and 100 pages (the file type is checked from the content), context (your side of the deal, contract type, personal data), a library with search and filters, approval status, a 30-day trash, and renaming. |
| **Analysis** | A background run with step-by-step progress. Users can stop a run and start it again. Saving the context does not start a run by itself. |
| **Results** | A risk score, risk by area, a list of findings with severity, a checklist, and the original document with each risky clause highlighted by severity, in both PDF and DOCX. |
| **Versions** | Upload a revised contract as a new version, compare two versions, and delete or restore a version. |
| **Assistant** | Chat about one contract. Answers cite its clauses, suggested questions help users start, and the history is kept. |
| **Reports** | Export the risk report as PDF or DOCX with the same content. |

### Key contributions

- Wrote the product requirements (PRD and SRS) and the system design decision records. After the baseline, every change went through a change request.
- Designed a modular monolith in C# (Domain, Application, Infrastructure, API) as the only service that writes business data. The AI worker never touches the database.
- Defined the backend–AI contract as shared JSON Schemas. Messages carry only IDs and S3 keys; the backend validates every result before it saves anything.
- Built the analysis state machine in C#. It tolerates duplicate and late messages, handles stop requests and worker errors, and fails a run after 10 minutes if no worker picks it up.
- Built the React frontend: contract library, PDF and DOCX viewers with clause highlights, results dashboard, assistant, version comparison, and organization management.
- Wrote the AWS infrastructure as code in C# CDK. The API runs on Fargate behind an internal load balancer that only CloudFront can reach, with no NAT gateway, and the stack is switched on only around demos to keep the cost low.
- Set up CI for backend, frontend, end-to-end, and security checks, and manual deploy workflows that sign in to AWS with GitHub OIDC instead of access keys.

### Architecture

![ContractGuard architecture](../assets/ContractGuard/architecture.png)

*Editable source: [architecture.drawio](../assets/ContractGuard/architecture.drawio)*

```mermaid
flowchart LR
    User[Browser] --> CF[CloudFront]
    CF -->|/*| SPA[S3: React app]
    CF -->|/api/*| ALB[Internal ALB] --> API[ASP.NET Core API<br/>ECS Fargate]
    API --> DB[(Supabase PostgreSQL)]
    API --> S3[S3: contracts and results]
    API -->|requests, chat, cancel| SQS[SQS queues]
    SQS --> Worker[AI worker<br/>AI team account]
    Worker -->|progress, results| SQS
    Worker --> S3
```

The browser reaches everything through one CloudFront domain. Contracts are uploaded straight to S3 with a signed URL. To analyze one, the API writes the job to S3 and puts a message on SQS. The AI worker runs in another AWS account, in a private subnet whose only way out to the Internet is a proxy. It reads the contract, runs its agents, writes the result to S3, and reports progress and results back through SQS. The API validates the result against the schema, then saves it to PostgreSQL.

### Environments and delivery

| Environment | How it runs |
|---|---|
| **Local** | Docker Compose with Postgres, LocalStack (S3, SQS), and Mailpit |
| **Staging (Railway)** | The web app and API on Railway, using the shared dev S3 and SQS on AWS |
| **Staging (AWS)** | The CDK stack above, deployed by a manual GitHub Actions workflow and switched on only around the showcase |

```text
Pull request → CI (backend, frontend, e2e, security) → merge
            → database migration → manual deploy (Railway or AWS) → health check
```

### Scope and limits

- The AI worker (document processing, agents, legal knowledge base) belongs to the AI team and lives in a separate repository. This case study covers the software engineering part.
- Scanned documents are not supported (no OCR). The interface is in Vietnamese; AI results and reports can be in English.
- A real production setup (own domain, production email, separate database) was not built.
