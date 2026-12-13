# Requirements Documentation Kit · [npm](https://www.npmjs.com/package/requirements-documentation-kit) · [Source code](https://github.com/thai-nhg/Requirements-Documentation-Kit) · [Agensi](https://www.agensi.io/skills/requirements-documentation-kit)

**English** · [Tiếng Việt](./RequirementsDocumentationKit.vi.md)

**A standards-based kit that guides an AI coding agent from a raw idea to a reviewed set of requirements documents**

**Project status:** Personal open-source project, published on npm (latest version 2.2.0, December 2026) and on the Agensi skill marketplace.

Writing good requirements usually needs a business analyst. This kit turns that work into rules that the user's own AI agent (Claude Code, Codex, or Antigravity) follows. The agent interviews the user a few questions at a time, writes the documents the user picked, and checks them. Whenever something is unclear, it asks instead of guessing, and it never invents dates, estimates, or prices. It also never approves its own work. The kit stops at requirements: it does not write wireframes, API contracts, or database schemas.

### Demo

![/rdk scans a sample bakery app, asks three questions, then writes the first documents](../assets/RequirementsDocumentationKit/demo.gif)

*`/rdk` on a sample project: it reads the meeting notes and the code, asks what it cannot know, then writes the project state, a BRD, and an open question sheet.*

![The local reader showing the same documents](../assets/RequirementsDocumentationKit/demo-panel.gif)

*The same documents in the local reader: a sidebar of documents, an outline, search, and clickable requirement IDs.*

### Project at a glance

| | |
|---|---|
| **Team** | Solo project |
| **What it is** | Agent rules and document templates in Markdown, six agent skills, and a small Node.js command line tool |
| **Documents** | BRS and/or BRD, StRS and/or PRD (Lean or Standard), SRS, and an optional Product Backlog and Release Plan |
| **Basis** | ISO/IEC/IEEE 29148:2018, EARS, ISO/IEC 25010:2023, ISO/IEC 29100, IIBA BABOK v3, Scrum Guide 2020, MoSCoW |
| **Agents** | Claude Code and Antigravity (`/rdk`), Codex (`$rdk`) |
| **Tooling** | Node.js standard library only (no npm dependencies), `node:test`, plain HTML/CSS/JS for the reader |
| **Delivery** | GitHub Actions publishes to npm with provenance on every version tag; demo GIFs recorded with VHS and Playwright |

### What the kit does

| Area | Capabilities |
|---|---|
| **Pipeline** | Seven stages from Project Setup to Delivery Planning. Each stage ends with a gate that only the user (or the approver for the profile) can pass. The current stage is saved in a project state file, so work resumes in the next session. |
| **Tailoring** | Three separate settings: the project profile (personal, team, or business), the tier (MVP to large), and a rigor level for each requirement domain, chosen from eight complexity drivers. Simple domains stay short; domains with formulas, permissions, or legal duties are written in full. |
| **Writing** | Requirement IDs such as `FR-AUTH-001`, EARS "shall" statements, measurable quality targets with a measurement method, and acceptance criteria. Documents can be written in English, Vietnamese, or another language. |
| **Questions** | When the agent is unsure, it asks with options and a recommendation. All open questions are collected in one answer sheet that the user fills in. |
| **Traceability** | Each item is written once and referenced by ID from goal to stakeholder need, feature, requirement, acceptance criterion, and release. |
| **Change control** | Change requests with impact analysis. A "premise sweep" finds text that still states an assumption that a later decision replaced. Retired items move to a register, and their IDs are never reused. |
| **Commands** | `/rdk` runs the pipeline; `/rdk-status`, `/rdk-validate`, `/rdk-change`, `/rdk-delivery`, and `/rdk-view` cover the common tasks on a project in progress. |
| **Tools** | `npx requirements-documentation-kit` installs or updates the kit; `check` finds duplicate, undefined, or retired IDs and table of contents gaps; `view` opens a local reader that reloads while the agent writes. |

### Key contributions

- Designed and wrote the whole kit: about 6,700 lines of agent rules, templates, and guides covering discovery, SRS writing, validation, change requests, traceability, and delivery planning.
- Mapped each document to its basis and kept the claims honest: BRS, StRS, and SRS follow ISO/IEC/IEEE 29148, while BRD, PRD, backlog, and release plan are grounded in BABOK, the Scrum Guide, and product practice, with no ISO conformance claimed.
- Wrote the agent skills as thin routers to the rules, with a once-a-day self-update and a read-only project scan that tells the agent whether it starts from an idea, documents, code, or a project in progress.
- Built the installer: one path for install and update, a backup of every replaced file, and a fixed list of folders it may write to, so user documents are never touched.
- Built `check` and the local reader on one shared Markdown scanner that runs in both Node.js and the browser. The reader listens only on `127.0.0.1` and serves only Markdown files inside the project folder.
- Set up release automation: a version tag runs a GitHub Actions workflow that checks the tag against `package.json`, publishes to npm with provenance, and creates a GitHub Release.
- Recorded reproducible demos: a scripted terminal recording that replays a real agent run on a sample bakery project, and a Playwright recording of the reader.

### Architecture

```mermaid
flowchart LR
    Pkg[npm package] -->|npx install / update| Kit[RDK/<br/>rules and templates]
    Pkg --> Skills[Agent skills<br/>/rdk and /rdk-*]
    User[User] --> Agent[AI agent<br/>Claude Code, Codex, Antigravity]
    Agent --> Skills
    Skills --> Kit
    Agent -->|writes| Docs[ProjectDocuments/<br/>BRD, PRD, SRS, ...]
    CLI[check / view] -->|reads| Docs
```

The kit has no server, database, or model of its own. The npm package copies the rules into an `RDK/` folder in the user's project and installs the skills where each agent looks for them. A skill finds the rules and loads only the files the current task needs. The agent writes the documents only in the output folder the user confirmed. The `check` command and the local reader read those documents.

### Delivery workflow

```text
Version tag (v*) → GitHub Actions: tag matches package.json → npm publish --provenance → GitHub Release
User's agent → once a day: npx requirements-documentation-kit@latest update (kit files only, with backup)
```

### Scope and limits

- The quality of the documents depends on the agent and model the user runs; the kit gives rules but cannot enforce them.
- Version 2.0 changed the SRS structure. Projects written with 1.x are not migrated automatically.
- Diagrams in the reader load Mermaid from a CDN, so they need an Internet connection.
- Tests cover the installer, the checker, and the reader's file access; there is no automated evaluation of the documents the agent writes.
