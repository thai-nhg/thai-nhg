# agent-crosshand · [PyPI](https://pypi.org/project/agent-crosshand/) · [Source code](https://github.com/thai-nhg/agent-crosshand) · [Agensi](https://www.agensi.io/skills/agent-crosshand)

**English** · [Tiếng Việt](./AgentCrosshand.vi.md)

**A kit that lets one AI coding agent hand work to other agent CLIs running headless, and move on to another agent when one runs out of quota**

**Project status:** Personal open-source project, published on PyPI (latest version 1.2.0, December 2026) and on the Agensi skill marketplace.

A developer often pays for several AI coding agents (Codex, Antigravity, Kiro, Copilot), each with its own quota. This kit lets the main agent, usually Claude Code, give a short brief to another agent's command line tool and get back only its answer. Workers are read-only by default, and the shared context lives in the project's files (`AGENTS.md`, `.handoff/STATE.md`), not in a chat session. When a worker hits its quota or is not logged in, the kit moves on to the next agent and tells it what the failed one had already done. On Windows, agents can also share a room: each runs in its own terminal window and they message each other to work on one goal.

### Demo

![Claude Code calls delegate.py, codex is out of quota, agy answers](../assets/AgentCrosshand/demo-terminal.gif)

*Claude Code hands a review to another agent: codex is out of quota, so the call moves on to agy, and Claude checks the findings before it reports them.*

![Room: Claude Code opens kiro and agy, the panel shows the map and the messages](../assets/AgentCrosshand/demo-panel.gif)

*A room: kiro and agy work on one goal in their own terminal windows, and the local panel shows who is working and what they write to each other.*

Both demos are simulated: the terminals and the agents' answers are staged; the `delegate.py` output and the panel are real.

### Project at a glance

| | |
|---|---|
| **Team** | Solo project |
| **What it is** | A Python command line tool the main agent calls through its shell, a room where agents talk to each other, a probe, a local web panel, and Markdown role and workflow files |
| **Workers** | Codex, Antigravity `agy`, Kiro, Copilot, or any command line agent the user adds |
| **Orchestrators** | Claude Code (`/ach-*` commands), Codex (`$ach`), Antigravity (`/ach`) |
| **Tooling** | Python standard library only (no dependencies), `uv`, `unittest` (154 tests, no real agent calls), plain HTML/CSS/JS for the panel |
| **Delivery** | GitHub Actions tests on Ubuntu and Windows on every push; a version tag publishes to PyPI with Trusted Publishing and creates a GitHub Release |

### What the kit does

| Area | Capabilities |
|---|---|
| **Delegation** | `delegate.py <agent> "<brief>"` runs the worker's CLI headless and prints only its answer and a session ID, so the main agent spends few tokens. `--session` continues the same conversation; `--role` points the worker at a role file (reviewer, architecture, testing, …). |
| **Agent choice** | `auto` picks an agent from the role's tier (`deep` or `standard`) using a priority list kept per machine, since each machine has different tools and subscriptions. |
| **Fallback** | Errors are sorted into quota, login, missing tool, a brief the tool cannot take, temporary, and fatal. All but the last move on to the next agent; the reset time in a quota message ("try again in 2h") keeps that agent at the end of the list until then. A circuit breaker cools down an agent that keeps failing. |
| **Handoff** | The next agent's brief says what the failed one did and which files it changed; with `--write`, those files are kept or reverted. Exit code 5 tells the main agent that no worker is left. |
| **Safety** | Workers are read-only unless `--write`, and only one writes at a time (a lock file). Briefs are never logged, secret-looking files are left out of `--diff`, and `--gate` reads its test command from a project file, never from an argument. |
| **Checks** | `--gate` runs the project's tests after a write; `--review` has a different agent review the change read-only, never the one that wrote it. Exit code 6 says that a review did not happen. |
| **Approvals** | A worker that needs a tool approval or an answer stops with `needs: …` (exit code 4); the main agent approves read-only tools itself, asks the user for the rest, and resumes the session. |
| **Room** | `room.py` (Windows; Kiro and Antigravity for now) opens each agent in its own real terminal window. They message each other, a lead agent reports the result, and the user can write to them too. Agents are read-only unless one is named as the writer, and permission questions always go to the user. |
| **Panel** | `probe.py` finds the installed agents and their models without an AI call. A local page shows a map of the agents running now, the open room and its messages, the priority list, custom agents, and the call log, in Vietnamese or English. |

### Key contributions

- Designed and wrote the whole kit: about 4,300 lines of Python and 1,500 lines of role and workflow rules, with no dependencies beyond the Python standard library.
- Wrote one adapter per agent CLI: its read-only and write flags, session resume, reasoning effort, tool approvals, and a parser for its JSON output, tokens, and errors.
- Built the fallback logic: error classes, reset times read from quota messages, a handoff note to the next agent, keep or revert for partly written files, and a circuit breaker, all computed from one JSON Lines call log.
- Built the room: a hub that types into real terminal windows, a small MCP server the agents use to message each other, a message limit, and shared notes that later rooms can read.
- Audited the whole kit and fixed 18 problems, each with a test that failed first. Most were about calling other programs on Windows: briefs cut at a line break, and workers that kept running after a timeout.
- Built the local panel on Python's `http.server` with an inline SVG worker map, and protected it as a local server: it binds to `127.0.0.1`, needs a random token, and checks the `Host` and `Origin` headers against DNS rebinding and cross-site requests.
- Packaged the kit as a `uv` tool (`agent-crosshand install | upgrade | version`) that keeps the repository layout inside the wheel, copies itself into a project again when the tool is newer, and works around Windows locking the running program during an upgrade.
- Set up CI on Ubuntu and Windows and a release workflow that checks the tag against `pyproject.toml`, smoke-tests the wheel, and publishes to PyPI with Trusted Publishing (no stored token).
- Improved the kit from use on real projects: required `file:line` evidence in worker answers, a rule that a skipped workflow step must be reported, and a lighter path for small features.

### Architecture

```mermaid
flowchart LR
    Main[Main agent<br/>Claude Code, Codex, agy] -->|shell: uv run| Del[delegate.py]
    Del -->|subprocess| Workers[Worker CLIs<br/>codex, agy, kiro, copilot, custom]
    Del -->|reads| Cfg[~/.agent-crosshand/agents.json<br/>per machine]
    Del -->|writes| Handoff[.handoff/<br/>log, lock, running workers]
    Main -->|shell: uv run| Room[room.py<br/>Windows]
    Room -->|terminal windows| Talk[kiro, agy<br/>message each other]
    Room -->|writes| Handoff
    Probe[probe.py] -->|writes models| Cfg
    Panel[panel.py<br/>127.0.0.1] -->|edits priority| Cfg
    Panel -->|reads| Handoff
```

The kit has no server or model of its own. Installing it copies six Python scripts, the role files, and the `/ach-*` commands into the project's `.claude/` folder. The main agent calls `delegate.py` like any shell command, and the script starts the worker's CLI as a subprocess. `room.py` opens real terminal windows instead. Settings that depend on the machine (installed agents, models, priority list) live in the user's home folder; everything that depends on the project (call log, write lock, running workers, room messages) lives in a git-ignored `.handoff/` folder.

### Delivery workflow

```text
Every push → GitHub Actions on Ubuntu and Windows: unit tests → build wheel → install it as a tool → install the kit into an empty project
Version tag (vX.Y.Z) → tag matches pyproject.toml → tests and smoke install → uv publish (Trusted Publishing) → GitHub Release
Installed projects → at most once an hour: copy the kit again when the uv tool is newer
```

### Scope and limits

- The kit calls each agent's own CLI, so it depends on their flags and output formats; a CLI update can break an adapter.
- Approving MCP tools is verified live on Antigravity and Kiro only; Codex and Copilot are untested. Copilot cannot be used with `--write`.
- Rooms run on Windows only, with Kiro and Antigravity. They recognize the input box by how each tool draws it, so an update can break that.
- Custom agents return plain text only (no tokens or sessions), and the kit cannot check that their read-only mode really is read-only.
- Tests cover the kit's own logic with fake CLIs; how well a worker follows its role depends on the model.
