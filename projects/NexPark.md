# NexPark (PBMS) · [Website](https://www.nexpark.id.vn/) · [Source code](https://github.com/Parking-Management-Team)

**English** · [Tiếng Việt](./NexPark.vi.md)

### Gate workspaces

| Check-in | Check-out | Combined gate |
|---|---|---|
| ![Staff check-in workspace](../assets/NexPark/Check-inPage.png) | ![Staff check-out workspace](../assets/NexPark/Check-outPage.png) | ![Combined check-in and check-out workspace](../assets/NexPark/CombinedGatePage.png) |

*The screenshots show the workspaces before a camera or parking session is active.*

**A parking management web application for drivers and building operators**

**Project status:** Public website online; academic project with operational demo workflows.

NexPark is the web interface for the Parking Building Management System (PBMS). It connects advance parking reservations with day-to-day gate operations, space management, pricing, and reporting. Drivers can manage vehicles and bookings, while staff, managers, and administrators use role-specific workspaces to run the parking facility.

> The public website presents the project. The gate screenshots above show staff workspaces; they do not demonstrate a completed transaction or a connection to a physical barrier.

### Project at a glance

| | |
|---|---|
| **Product** | Driver portal and role-based parking operations workspaces |
| **Contribution** | Led the backend check-in/check-out flow; drafted project documentation and feature/solution proposals with team input; supported other flows and built basic demo UI |
| **Frontend** | Next.js App Router, React, TypeScript, Tailwind CSS |
| **Backend** | ASP.NET Core (.NET 10), C#, REST APIs, Entity Framework Core |
| **Data** | PostgreSQL; EF Core migrations |
| **Integrations** | VNPay Sandbox, Google sign-in, email OTP, license plate OCR via Plate Recognizer |
| **Development and checks** | Docker Compose, GitHub Actions CI, unit tests |

### What the application does

| Area | Capabilities |
|---|---|
| **Drivers** | Register or sign in, manage vehicles, view parking information, make and manage advance bookings, and review sessions and payments. |
| **Gate staff** | Check vehicles in and out, look up bookings, assign parking spaces, manage cards, and record incidents such as lost cards. Camera/OCR can assist with plate entry; manual entry remains available. |
| **Managers and administrators** | Manage buildings, floors, zones, spaces, vehicle types, pricing policies, accounts, blacklists, and system settings; view operational and revenue dashboards. |
| **Core rules** | Check capacity and booking conflicts, track space occupancy, calculate parking fees, apply configured grace periods and penalties, and process cash or VNPay Sandbox payments. |

Monthly subscriptions have partial data and code support but are **not a complete end-to-end user flow**. Physical barrier control is outside the implemented demo. Authorization coverage and some frontend–backend contracts still need work before production use.

### Key contributions

- Took primary responsibility for the vehicle check-in/check-out backend flow: the API and service logic that records entry, manages an active parking session, and processes exit.
- Connected that flow to related booking, vehicle, parking-space, card, and payment data so the gate workflow could be demonstrated end to end.
- Wrote project documentation, proposed features and solution approaches, and refined them through discussion with the team. The resulting decisions were collaborative.
- Helped with other backend flows and built basic Next.js screens and API connections to exercise the backend during demos.

### Architecture

```mermaid
flowchart LR
    Users[Drivers and parking team] --> Web[Next.js web app]
    Web --> API[ASP.NET Core REST API]
    API --> App[Application services and domain rules]
    App --> Data[EF Core repositories]
    Data --> DB[(PostgreSQL)]
    App --> External[VNPay Sandbox / Google / Email / OCR]
```

The frontend groups screens by feature and calls the API through a shared client. The backend separates HTTP controllers, application services, domain logic, and infrastructure. PostgreSQL stores bookings, sessions, payments, parking spaces, and related records. Background workers handle time-based tasks such as expired bookings.

### Delivery workflow

The repositories include Dockerfiles and a Docker Compose setup for running the web app and API together. GitHub Actions workflows are configured to build both applications, check the frontend, and run backend unit tests. The public website is available at the link in the title; an automated production deployment workflow is not established in the repository.

```text
Code change -> GitHub Actions checks -> local/container demo
```

### Source and visibility

The web and API repositories are public under the [Parking-Management-Team GitHub organization](https://github.com/Parking-Management-Team). The website and the three gate-workspace screenshots can also be viewed directly. The feature list reflects the implementation examined for this case study, with incomplete flows called out explicitly.
