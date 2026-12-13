# VinFastHappy · [Website](https://vinfasthappy.com)

**English** · [Tiếng Việt](./VinFastHappy.vi.md)

**Commercial website and internal operations platform for a VinFast electric vehicle business**

**Source code:** Private commercial repository

VinFastHappy brings the customer-facing catalog and the team's daily operations into one application. Visitors can explore vehicles, read news, find branches, and request advice. Authorized staff use dedicated workspaces to manage the information behind those experiences.

> This case study describes the system without publishing source code, customer records, business data, credentials, or internal workspace screenshots.

### Project at a glance

| | |
|---|---|
| **Product** | Public website with role-based internal workspaces |
| **Role** | Sole developer: requirements, system design, UI, APIs, data modeling, authentication, testing, deployment, and production operation |
| **Frontend** | Next.js App Router, React, TypeScript, Tailwind CSS |
| **Backend** | ASP.NET Core, Entity Framework Core, REST APIs |
| **Data and media** | PostgreSQL on Neon, Cloudinary |
| **Integrations** | Brevo transactional email, Google Analytics 4, Google Search Console |
| **Delivery** | Cloudflare, Railway, GitHub Actions |
| **Testing** | xUnit unit tests, PostgreSQL integration tests, Playwright end-to-end tests, frontend contract tests |

### What the application does

| Area | Capabilities |
|---|---|
| **Public experience** | Vehicle catalog with filters and sorting, product details, news, policy pages, branch information, and contact requests with privacy consent. |
| **Content and catalog** | Staff workflows for products, filter groups, categories, articles, website settings, and a shared media library. |
| **Operations** | Branch and staff management, internal announcements, lead handling with email notification, and administrative views for orders. |
| **Website insights** | A management dashboard that combines cookie-free first-party events with Google Analytics 4 and Search Console data. |
| **Access control and privacy** | Staff authentication, role-based permissions, branch-scoped data, password recovery, audit history, data retention, and personal-data export or anonymization on request. |

The codebase also contains customer accounts, checkout, and service booking flows. These are controlled by release flags and are **not part of the public production experience** described here.

### What I built

I built and run the whole application alone, from requirements to production:

- Wrote the requirements and design documents (BRD, PRD, SRS, design system) that the system is built from.
- Built responsive public pages and role-specific workspaces with Next.js, React, and TypeScript.
- Developed ASP.NET Core endpoints and application services for catalog, content, branches, customer requests, and administration.
- Modeled relational data with Entity Framework Core and PostgreSQL, including migrations for evolving features.
- Implemented staff authentication, permission checks, password recovery, and audit visibility.
- Integrated Cloudinary for media and Brevo for transactional email, and built the delivery path across CI, staging, and production.
- Built the website insights dashboard and the privacy features: consent capture, audit with request metadata, retention, and personal-data requests.
- Wrote automated tests at each layer: application services, PostgreSQL behavior, API permission coverage, and browser flows.

### Architecture

![VinFastHappy production architecture](../assets/VinFastHappy/architecture.png)

*Editable source: [architecture.drawio](../assets/VinFastHappy/architecture.drawio)*

```mermaid
flowchart LR
    Visitor[Visitors and staff] --> Edge[Cloudflare<br/>DNS, proxy, HTTPS]
    Edge --> Web[Next.js on Railway<br/>UI and same-origin API layer]
    Web -->|private service connection| API[ASP.NET Core API on Railway]
    API --> DB[(PostgreSQL on Neon)]
    API --> Media[Cloudinary media storage]
    API --> Mail[Brevo email]
    API --> Google[GA4 and Search Console]
```

The browser uses the Next.js application for both pages and `/api/*` requests. Next.js forwards API traffic to a private ASP.NET Core service. Business data lives in PostgreSQL; uploaded media lives in Cloudinary. The API sends email through Brevo and reads Google Analytics 4 and Search Console reports for the management dashboard.

### Delivery workflow

GitHub Actions runs CI and deploys a verified revision to staging. Production deployment uses a version tag and requires the staging verification for the same revision. Database migrations and health checks are part of the deployment workflow; a GitHub Release follows production acceptance.

```text
Code change → CI → Staging verification → Version tag
            → Production migration and deployment → Health checks → Release
```

### Source and visibility

The repository is private because this is a commercial application. The public website is linked in the title; internal screens and business data are intentionally excluded from this case study. This document reflects the implemented architecture and distinguishes released features from work still in development.
