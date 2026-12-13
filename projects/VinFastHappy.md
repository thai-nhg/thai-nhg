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
| **My contribution** | Full-stack development across UI, APIs, data modeling, authentication, and deployment |
| **Frontend** | Next.js App Router, React, TypeScript, Tailwind CSS |
| **Backend** | ASP.NET Core, Entity Framework Core, REST APIs |
| **Data and media** | PostgreSQL on Neon, Cloudinary |
| **Delivery** | Cloudflare, Railway, GitHub Actions |

### What the application does

| Area | Capabilities |
|---|---|
| **Public experience** | Vehicle catalog and product details, news, branch information, and contact requests. |
| **Content and catalog** | Staff workflows for products, categories, website content, and images. |
| **Operations** | Branch and staff management, internal announcements, and administrative views for customer requests and orders. |
| **Access control** | Staff authentication, role-based permissions, scoped access to data, password recovery, and audit history. |

The codebase also contains customer accounts, checkout, and service booking flows. These are controlled by release flags and are **not part of the public production experience** described here. Newer content and shared media workflows are under development and should not be read as already deployed.

### My work

- Built responsive public pages and role-specific workspaces with Next.js, React, and TypeScript.
- Developed ASP.NET Core endpoints and application services for catalog, content, branches, customer requests, and administration.
- Modeled relational data with Entity Framework Core and PostgreSQL, including migrations for evolving features.
- Implemented staff authentication, permission checks, password recovery, and audit visibility.
- Integrated Cloudinary for media and set up the delivery path across CI, staging, and production.

### Architecture

```mermaid
flowchart LR
    Visitor[Visitors and staff] --> Edge[Cloudflare<br/>DNS, proxy, HTTPS]
    Edge --> Web[Next.js on Railway<br/>UI and same-origin API layer]
    Web -->|private service connection| API[ASP.NET Core API on Railway]
    API --> DB[(PostgreSQL on Neon)]
    API --> Media[Cloudinary media storage]
```

The browser uses the Next.js application for both pages and `/api/*` requests. Next.js forwards API traffic to a private ASP.NET Core service. Business data lives in PostgreSQL; uploaded media lives in Cloudinary.

### Delivery workflow

GitHub Actions runs CI and deploys a verified revision to staging. Production deployment uses a version tag and requires the staging verification for the same revision. Database migrations and health checks are part of the deployment workflow; a GitHub Release follows production acceptance.

```text
Code change → CI → Staging verification → Version tag
            → Production migration and deployment → Health checks → Release
```

### Source and visibility

The repository is private because this is a commercial application. The public website is linked in the title; internal screens and business data are intentionally excluded from this case study. This document reflects the implemented architecture and distinguishes released features from work still in development.
