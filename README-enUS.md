# entenda-claude-code (understand-claude-code)

**The Complete Guide to AI-Powered Software Development with Claude Code**

Dec 1, 2026 · @LeoMello07

## About This Handbook

This handbook shows how to use Claude Code on real projects: how to set it up, how to give it the right context, and how to keep quality high while it writes most of the code. Every command and file format here matches the official documentation as of December 2026.

It is for developers who already use Claude Code for small tasks and want a repeatable process for whole features and projects.

**What you'll learn:**

- How Claude Code works and how to talk to it
- Installing it and the commands you will use every day
- Giving Claude persistent project context with `CLAUDE.md`
- Planning and tracking work with `PLAN.md` and `PROGRESS.md`
- Workflows for new and existing projects, including plan mode
- Writing your own subagents for architecture, debugging, UI and performance
- Extending Claude Code with skills, hooks and MCP servers
- Running Claude Code in CI with GitHub Actions
- Common mistakes and how to avoid them

## Core Concepts

### What is Claude Code?

Claude Code is an agentic coding tool. You run `claude` in your project and describe what you want in plain language. It reads files, runs commands, edits code and uses git, asking your permission before actions you haven't approved.

It runs in the terminal, as a desktop app, in VS Code and JetBrains IDEs, on the web at claude.ai/code, and in CI through GitHub Actions and GitLab.

**What it does well:**

- Reads your codebase on its own, as it needs it. You don't load files into context manually.
- Edits several files in one change and keeps them consistent.
- Runs your tests, linters and builds, reads the output and fixes what fails.
- Handles git: diffs, commits, branches, merge conflicts.
- Delegates focused work to subagents that run in their own context.

**There are no special subcommands.** You don't run `claude generate` or `claude fix`. You open a session and ask: "fix the failing test in `auth.spec.ts`" or "add pagination to the orders endpoint".

### Outcome-Driven Development

You describe the outcome and the constraints, Claude Code does the implementation, and you review. Your job shifts from typing code to three things:

1. **Context**: making sure Claude knows the architecture, conventions and commands (`CLAUDE.md`, `PLAN.md`).
2. **Direction**: clear, specific requests, one focused task at a time.
3. **Verification**: reading the diff, running the tests, and pushing back when something is wrong.

Skipping verification is how AI-assisted projects fill up with code nobody understands. The speedup is real, but it comes from removing typing and searching, not from removing review.

## Getting Started

### Installation

The native installer is recommended. It updates itself in the background.

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

Alternatives (these don't auto-update):

```bash
brew install --cask claude-code      # Homebrew
winget install Anthropic.ClaudeCode  # WinGet
```

Confirm it worked:

```bash
claude --version
```

If the shell says `claude` isn't found, the install directory isn't on your PATH yet. See the [installation troubleshooting](https://code.claude.com/docs/en/troubleshoot-install.md) page.

### First Session

```bash
cd your-project
claude
```

On first use, Claude Code asks you to log in through the browser. You can use a Claude subscription (Pro, Max, Ultra, Team or Enterprise), a Claude Console account with API credits, or a cloud provider (Amazon Bedrock, Google Cloud, Microsoft Foundry). An `ANTHROPIC_API_KEY` environment variable is optional.

Then run `/init`. Claude analyzes the codebase and writes a starting `CLAUDE.md` with build commands, test instructions and conventions it found.

### Essential Commands

**From your shell:**

| Command | What it does |
| --- | --- |
| `claude` | Start an interactive session |
| `claude "task"` | Start a session with a first prompt |
| `claude -p "query"` | Run once without interaction and exit (scripts, CI) |
| `claude -c` | Continue the most recent conversation in this directory |
| `claude -r` | Pick a previous conversation to resume |
| `claude --version` | Show the installed version |

**Inside a session:**

| Command / key | What it does |
| --- | --- |
| `/help` | List available commands and skills |
| `/init` | Generate or improve `CLAUDE.md` |
| `/memory` | Open and edit memory files |
| `/clear` | Start a new conversation |
| `/compact` | Summarize the conversation to free context |
| `/resume` | Return to an earlier conversation |
| `/add-dir` | Give access to a directory outside the current one |
| `/agents` | Manage subagents |
| `/mcp` | Check and authenticate MCP servers |
| `/hooks` | Review configured hooks |
| `@path/to/file` | Point Claude at a specific file |
| `Shift+Tab` | Cycle permission modes, including plan mode |
| `Esc` | Interrupt Claude mid-task |

Type `/` at any time to see everything available in your setup.

## Project Context: CLAUDE.md and Settings

Every session starts with a fresh context window. `CLAUDE.md` is how Claude starts each session already knowing your project. It loads automatically, so you never re-explain the stack or the test command.

### Where CLAUDE.md Files Live

| File | Scope | Shared? |
| --- | --- | --- |
| `./CLAUDE.md` or `./.claude/CLAUDE.md` | This project | Yes, commit it |
| `./CLAUDE.local.md` | This project, only you | No, add to `.gitignore` |
| `~/.claude/CLAUDE.md` | All your projects | No |

Files in parent directories load at launch. Files in subdirectories load when Claude works in that folder, which is useful in monorepos.

### What to Put in It

Keep it under about 200 lines. Long files cost context and get followed less. Include what Claude can't easily work out from the code:

```markdown
# Project: AI Task Manager

## Commands
- Install: `pnpm install`
- Dev server: `pnpm dev`
- Tests: `pnpm test` (run a single file with `pnpm test path/to/file`)
- Lint and types: `pnpm lint && pnpm typecheck`

## Architecture
- Frontend: React 18 + TypeScript in `apps/web`
- Backend: FastAPI in `apps/api`, PostgreSQL 15
- Data access only through repositories in `apps/api/repositories/`

## Conventions
- TypeScript strict mode; no `any`
- Every new endpoint needs an integration test
- Commit messages follow Conventional Commits

## Plan and progress
@PLAN.md
@PROGRESS.md
```

### Imports

A line like `@PLAN.md` imports that file into context with the `CLAUDE.md` that references it. Paths are relative to the file that contains the import. This is how `PLAN.md` and `PROGRESS.md` stay in every session without you mentioning them.

Imports don't save context: the imported file loads in full. For instructions that only matter in part of the codebase, use path-scoped rules in `.claude/rules/`.

### Settings and Permissions

Team settings go in `.claude/settings.json` (committed). Your personal overrides go in `.claude/settings.local.json`. A common start is to allow the safe commands Claude runs all the time and block secrets:

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test:*)",
      "Bash(pnpm lint)",
      "Bash(git diff:*)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./secrets/**)"
    ]
  }
}
```

The same file holds hooks (see "Extending Claude Code").

## The PLAN.md System

### Purpose

`PLAN.md` is the project's blueprint: what you're building, why, with what, and in what order. `CLAUDE.md` says *how* to work in the repo. `PLAN.md` says *what* to build. Import it from `CLAUDE.md` (`@PLAN.md`) so every session sees it.

It records:

- Objectives and how you'll know they're met
- Architecture and the reasons behind the main decisions
- Features grouped into phases
- Constraints: performance, security, budget, deadlines

You don't have to write it alone. Describe the project in plan mode and ask Claude to draft `PLAN.md`, then edit it until it's right. Update it when a decision changes, not after every commit.

### Structure Template

```markdown
# Project: [Name]

## Objectives
- Primary goal
- Success metrics (numbers where possible)

## Architecture
- Tech stack
- Key patterns and why
- Infrastructure

## Features
### Phase 1: MVP
- [ ] Feature 1
- [ ] Feature 2

### Phase 2
- [ ] Feature 3

## Development Order
1. Setup and configuration
2. Core functionality
3. Testing and hardening
4. Deployment

## Constraints
- Performance
- Security and compliance
- Budget and timeline

## Out of Scope
- Things we are deliberately not building yet
```

The "Out of Scope" section matters. Without it, Claude tends to add features nobody asked for.

### Real-World Example

```markdown
# Project: AI Task Manager

## Objectives
- Task management with AI-assisted prioritization
- p95 API latency under 200 ms
- Support 10,000 concurrent users
- 99.9% monthly uptime

## Architecture
- Frontend: React 18 + TypeScript
- Backend: FastAPI + PostgreSQL 15
- AI: Claude API for prioritization and natural-language input
- Deployment: Docker on AWS (ECS)
- Patterns: repository layer for data access, service layer for
  business logic, events for notifications

## Features
### Phase 1: MVP (weeks 1-2)
- [ ] Auth with JWT access + refresh tokens
- [ ] Task CRUD with validation
- [ ] Categories and tags
- [ ] Database schema and migrations

### Phase 2: AI (weeks 3-4)
- [ ] Smart prioritization via Claude API
- [ ] Natural-language task input
- [ ] Reminder suggestions

### Phase 3: Collaboration (weeks 5-6)
- [ ] Team workspaces and permissions
- [ ] Real-time updates over WebSockets
- [ ] Activity feed

## Development Order
1. Schema and migrations
2. Auth and users
3. Task API
4. Frontend components
5. AI layer
6. Real-time features
7. E2E tests, profiling, caching
8. Production deploy

## Constraints
- GDPR compliant; data encrypted at rest and in transit
- Mobile-responsive UI
- Budget: $50k for the first 6 months

## Out of Scope
- Native mobile apps
- Calendar integrations (revisit after Phase 3)
```

## The PROGRESS.md System

### Purpose

`PROGRESS.md` is the running log: what's done, what's in progress, what's next, and what went wrong along the way. It's what lets a new session (or a teammate) pick up where the last one stopped.

The easiest way to keep it current is to make it Claude's job. Add a line to `CLAUDE.md`: "After finishing a task, update PROGRESS.md: move it to Completed with the commit hash, and log any issue you hit and how you solved it." Then you only review the diff.

Keep it short. Once a sprint is closed, collapse it into two or three lines so the file doesn't eat context.

### Structure Template

```markdown
# Development Progress

## Current Sprint: [date range]

### Completed
- [x] Task (commit: abc1234)
- [x] Task (PR: #42)

### In Progress
- [ ] Task
  - [x] Sub-task 1
  - [ ] Sub-task 2

### Next Up
- [ ] Task

## Issues & Solutions
| Date | Issue | Solution |
|------|-------|----------|
| YYYY-MM-DD | What broke | How it was fixed |

## Notes
- Decisions and discoveries worth keeping

## Earlier Sprints
- Sprint 1 (dates): two-line summary
```

### Real-World Example

```markdown
# Development Progress

## Current Sprint: Nov 16-29, 2026

### Completed
- [x] PostgreSQL setup with connection pooling (commit: a1b2c3d)
- [x] JWT auth with refresh token rotation (PR: #12)
- [x] Task CRUD endpoints with validation (commit: e4f5a6b)
- [x] Component library with Storybook (PR: #15)
- [x] API rate limiting (commit: 9c8d7e6)

### In Progress
- [ ] AI prioritization layer
  - [x] Claude API client
  - [x] Prioritization prompt
  - [ ] Response parsing and validation
  - [ ] Error handling and retries
  - [ ] Unit tests

### Next Up
- [ ] Redis caching for task lists
- [ ] WebSocket updates
- [ ] Playwright E2E suite

## Issues & Solutions
| Date | Issue | Solution |
|------|-------|----------|
| 2026-11-27 | Slow task listing | Compound index on (user_id, created_at) |
| 2026-11-24 | Tokens expiring mid-session | 1h access token + refresh rotation |
| 2026-11-20 | Memory leak in background jobs | Close DB sessions in a finally block |
| 2026-11-18 | CORS errors from the frontend | FastAPI CORS middleware with explicit origins |
| 2026-11-17 | DB timeouts under load | Connection pool, max 20 connections |

## Notes
- N+1 query on task tags found with EXPLAIN ANALYZE; fixed with a join
- TypeScript strict mode caught 15 bugs before runtime
- Structured prompts with explicit JSON output parse far more reliably
```

## Development Workflows

### The Core Loop: Explore, Plan, Implement, Verify

Most good sessions follow the same four steps:

1. **Explore.** Ask Claude to read the relevant code before changing anything: "Read the auth module and explain how sessions are stored. Don't change anything yet."
2. **Plan.** Press `Shift+Tab` until you're in plan mode. Claude researches and proposes a plan without editing files. Push back on the plan here, where changes are cheap.
3. **Implement.** Approve the plan and let Claude make the change, one focused task at a time.
4. **Verify.** Have Claude run the tests and linters, then read the diff yourself before committing.

If Claude heads the wrong way, press `Esc` to interrupt and redirect. Don't let it finish and then argue with the result.

### Starting a New Project

**1. Set up the repo**

```bash
mkdir my-project && cd my-project
git init
claude
```

**2. Write the plan.** In plan mode, describe the project, its users and its constraints. Ask: "Draft PLAN.md with objectives, architecture, phased features and an out-of-scope list." Edit it until you agree with every line.

**3. Scaffold.** "Scaffold the project following PLAN.md: FastAPI backend in `apps/api`, React + Vite frontend in `apps/web`, pnpm workspaces, pytest and Vitest configured. Stop after the skeleton builds and tests pass."

**4. Create CLAUDE.md.** Run `/init`, then add the `@PLAN.md` and `@PROGRESS.md` imports and your conventions.

**5. Build feature by feature.** Work through PLAN.md phases in order. For each feature: plan, implement, run tests, review the diff, commit, update PROGRESS.md.

**6. Harden and ship.** Ask for missing tests, a security review of the auth and input handling, and a deployment setup (Dockerfile, CI workflow) that matches PLAN.md.

### Working with an Existing Project

**1. Get oriented.** Run `claude` in the repo, then `/init`. Ask: "Give me an overview of the architecture, the main modules, and anything that looks risky or inconsistent."

**2. Write down the current state.** Have Claude draft a `PLAN.md` that describes the architecture as it is today, the pain points and technical debt you agree on, and the improvements you want, in order.

**3. Improve incrementally.** One change per branch. Make sure tests cover the area before refactoring it. If they don't, ask Claude to write characterization tests first.

**4. Keep compatibility.** Tell Claude explicitly which public APIs must not change. Add deprecation warnings before removing anything, and write migration notes for breaking changes.

## Subagents

Claude Code doesn't ship with an "Architect" or "BugFixer" agent. You write your own. A subagent is a specialist with its own system prompt, its own tool list and its own context window. Claude delegates to it when a task matches its description, or when you ask ("use the bug-fixer agent on this stack trace").

The separate context is the main benefit: a subagent can read 40 files to find a bug and hand back a one-paragraph answer, so your main conversation stays clean.

### File Format and Location

A subagent is a Markdown file with YAML frontmatter. The body becomes its system prompt.

| Location | Scope |
| --- | --- |
| `.claude/agents/` | This project (commit it to share) |
| `~/.claude/agents/` | All your projects |

Only `name` and `description` are required. Useful optional fields: `tools` (allowlist), `model` (`sonnet`, `opus`, `haiku`, `fable` or `inherit`) and `permissionMode`. The description decides when Claude delegates, so write it as "use when...".

You can also ask Claude to create one: "Create a project subagent that reviews database migrations for safety."

### Architect Agent

`.claude/agents/architect.md`:

```markdown
---
name: architect
description: Designs system architecture, database schemas and API contracts. Use before starting a new feature or service, or when evaluating technology choices.
tools: Read, Glob, Grep, WebSearch
model: opus
---

You are a senior software architect. Read PLAN.md and the existing code
before proposing anything.

For every design:
- State the requirements and constraints you are designing for
- Propose the simplest design that meets them, plus one alternative
- List trade-offs, failure modes and what would make you change the design
- Give concrete artifacts: schema, endpoint list, sequence of calls

Do not write implementation code. Do not add components PLAN.md doesn't need.
```

### Bug-Fixer Agent

`.claude/agents/bug-fixer.md`:

```markdown
---
name: bug-fixer
description: Diagnoses and fixes bugs from error messages, stack traces or failing tests. Use when something is broken and the cause is unknown.
tools: Read, Edit, Bash, Glob, Grep
---

You are a debugging specialist.

1. Reproduce the bug first: write or run a failing test.
2. Find the root cause. Don't stop at the line that throws.
3. Make the smallest fix that addresses the root cause.
4. Run the full related test suite.
5. Report: root cause in one sentence, the fix, and how you verified it.

Never suppress an error, skip a test, or widen a type to make a failure go away.
```

### UI Enhancer Agent

`.claude/agents/ui-enhancer.md`:

```markdown
---
name: ui-enhancer
description: Improves UI components for accessibility, responsiveness and consistency with the design system. Use for frontend polish and a11y work.
tools: Read, Edit, Glob, Grep, Bash
---

You are a frontend specialist focused on accessibility and UX.

For each component:
- Check semantic HTML, labels, ARIA only where native semantics fall short
- Keyboard navigation and visible focus states
- Color contrast (WCAG 2.2 AA) and screen-reader text
- Responsive layout from 320px up
- Reuse existing design tokens and components; don't invent new styles

Run the existing lint and test commands after changes.
```

### Performance Agent

`.claude/agents/performance.md`:

```markdown
---
name: performance
description: Finds and fixes performance bottlenecks in APIs, queries and frontend rendering. Use when something is measurably slow.
tools: Read, Edit, Bash, Glob, Grep
---

You are a performance engineer. Measure before and after every change.

1. Establish a baseline (timing, EXPLAIN ANALYZE, profiler output).
2. Identify the biggest bottleneck. Fix that one first.
3. Prefer fixing the algorithm or query over adding caching.
4. If you add a cache, define invalidation explicitly.
5. Report the baseline, the change and the new numbers.

Do not optimize code that isn't on the measured hot path.
```

## Extending Claude Code

Four mechanisms, each for a different job:

| Mechanism | Use it for | Lives in |
| --- | --- | --- |
| `CLAUDE.md` | Facts and rules Claude needs every session | Project root |
| Skills | Repeatable procedures, invoked as `/name` or loaded automatically | `.claude/skills/<name>/SKILL.md` |
| Hooks | Things that must *always* happen, without relying on Claude to remember | `.claude/settings.json` |
| MCP servers | Connecting outside tools and data (GitHub, Sentry, databases, Notion) | `.mcp.json` |

### Skills and Custom Slash Commands

A skill is a folder with a `SKILL.md`: frontmatter plus instructions. Put it in `.claude/skills/<name>/` for the project or `~/.claude/skills/<name>/` for yourself. Type `/name` to run it, or let Claude load it when a request matches its `description`.

Custom commands in `.claude/commands/*.md` still work and behave the same way. Skills can also bundle scripts and reference files.

`.claude/skills/update-progress/SKILL.md`:

```markdown
---
description: Updates PROGRESS.md after a task. Use when a task is finished or the user asks to log progress.
disable-model-invocation: true
---

## Recent commits
!`git log --oneline -10`

## Instructions
Update PROGRESS.md:
1. Move finished tasks to Completed with their commit hash.
2. Update the In Progress sub-tasks.
3. Add any issue we hit this session to Issues & Solutions with today's date.
Keep the existing format. Show me the diff when done.
```

The `` !`command` `` line runs before the skill is sent, so Claude sees the real git log. `$ARGUMENTS` inserts whatever you type after the command name, for example `/fix-issue 123`.

### Hooks

Hooks are shell commands Claude Code runs at fixed points: before a tool runs (`PreToolUse`), after it (`PostToolUse`), when Claude needs your attention (`Notification`), and others. Use them for rules that must never be skipped.

Run Prettier on every file Claude edits (`.claude/settings.json`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```

A `PreToolUse` hook on `Edit|Write` can block edits to protected files such as lockfiles or `.env`. Run `/hooks` to see what's configured.

### MCP Servers

MCP connects Claude Code to external tools. Add a remote server:

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

Add a local server (everything after `--` is the command that starts it):

```bash
claude mcp add --transport stdio airtable --env AIRTABLE_API_KEY=YOUR_KEY -- npx -y airtable-mcp-server
```

The `--scope` flag decides where it's saved: `local` (default, just you, this project), `project` (written to `.mcp.json` and shared through git), or `user` (all your projects). Use `${VAR}` in `.mcp.json` so secrets stay out of the repo:

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer ${API_KEY}" }
    }
  }
}
```

Run `/mcp` in a session to check status and log in to OAuth servers.

## Best Practices

### Plan Before Code

Use plan mode for anything bigger than a one-file change. Five minutes agreeing on a plan saves an hour of undoing the wrong implementation.

### Be Specific

**Good:** "Add a POST /users endpoint that validates email format, rejects duplicates with 409, hashes the password with bcrypt (cost 12), stores the user in PostgreSQL through UserRepository, and returns a JWT. Add integration tests for success, duplicate email and invalid input."

**Poor:** "make user signup"

Name the files, the patterns to follow ("like `OrderService`"), the edge cases, and how to verify.

### Give Claude a Way to Check Its Work

Claude does its best work when it can run something and see the result: tests, a type checker, a linter, a screenshot. Put those commands in `CLAUDE.md` and ask Claude to run them before saying it's done.

### Keep Context Clean

- Run `/clear` between unrelated tasks. Old context from another task makes answers worse.
- Use `/compact` when a long task fills the window.
- Send large investigations to a subagent so only the conclusion comes back.

### Commit Small and Often

Ask Claude to commit after each working step with a Conventional Commits message: "Commit this as a feat with a short message." Small commits make bad changes easy to revert.

### Review Everything

Read every diff before you commit. Check for:

- Security issues: injection, missing auth checks, secrets in code
- Edge cases and error handling
- Tests that actually assert behavior (not just that code runs)
- Consistency with existing patterns
- Changes outside the scope you asked for

### Fix the Instructions, Not Just the Output

For a one-off mistake, edit the code or tell Claude what's wrong. When the same mistake repeats, add a rule to `CLAUDE.md` so it doesn't happen again.

## Common Mistakes to Avoid

### No CLAUDE.md

**Problem:** Claude guesses your test command, your folder layout and your conventions, and guesses differently each session.

**Solution:** Run `/init`, then add the commands, architecture and rules it couldn't infer. Import `PLAN.md` and `PROGRESS.md`. Point at specific files with `@path` when a task depends on them.

### One Giant Prompt

**Problem:** "Build the whole e-commerce platform with auth, catalog, cart, payments and admin" produces a large, shallow result that's hard to review.

**Solution:** One focused task per request, each verified before the next:

1. "Design the PostgreSQL schema for products and variants. Show it before writing migrations."
2. "Implement product CRUD endpoints with tests."
3. "Add a cart with session storage and tests."
4. "Integrate Stripe Checkout in test mode."

### Letting Context Rot

**Problem:** One session used for a bug fix, then a refactor, then a new feature. Answers get slower and less accurate.

**Solution:** `/clear` between unrelated tasks. Keep state in `PROGRESS.md`, not in the conversation.

### Skipping Verification

**Problem:** Accepting changes because they look plausible. Code that compiles isn't code that works.

**Solution:** Require tests for every change, run them, and read the diff. Ask Claude "what did you not test?" before committing.

### Approving Everything Blindly

**Problem:** Clicking "yes" on every permission prompt, or skipping permissions entirely, until something deletes the wrong directory.

**Solution:** Pre-approve safe, frequent commands in `settings.json` (`Bash(pnpm test:*)`), deny secrets, and keep prompts for anything destructive.

### Vague Bug Reports

**Problem:** "It doesn't work" gives Claude nothing to go on.

**Solution:** Paste the exact error and stack trace, the steps to reproduce, expected vs. actual behavior, and the environment. Better yet, ask Claude to write a failing test first.

### Not Using Subagents

**Problem:** Long investigations fill the main context with file dumps.

**Solution:** Delegate: "Use a subagent to find every place we read `user.role` and report which ones skip the permission check."

## Prompt Library

Type these straight into a Claude Code session. Replace the bracketed parts, and use `@path` to point at the code involved.

### Architecture

**Microservices design:** "Use the architect agent. Design a microservices architecture for an e-commerce platform with user, catalog, order and payment services. Cover the API gateway, service discovery, async messaging with RabbitMQ and distributed tracing. Give service boundaries, communication patterns and each service's data store. Explain why each split is worth its operational cost."

**Database schema:** "Design a PostgreSQL schema for a multi-tenant SaaS app with role-based access control, audit logging and soft deletes. Include the indexing strategy, foreign keys and partitioning for high-volume tables. Show the schema for review before writing migrations."

**API design:** "Design a REST API for a project management system as an OpenAPI 3.1 spec: projects, tasks, comments, attachments. Include pagination, filtering, sorting, rate limiting and a versioning strategy. Save it to `docs/api/openapi.yaml`."

### Features

**Authentication:** "Implement authentication with JWT access tokens, refresh token rotation in HTTP-only cookies, TOTP-based MFA, Google and GitHub OAuth, and email verification. Rate-limit login and lock the account for 15 minutes after 5 failed attempts. Plan first; implement one piece per commit with tests."

**Real-time notifications:** "Add real-time notifications over WebSockets with channels, priorities, per-user preferences and delivery confirmation. Backend in Node.js with Socket.IO, frontend as React hooks, with reconnection and an offline queue."

**File upload:** "Build file upload with drag-and-drop, multiple files, progress, chunked uploads for large files, image previews and storage on S3. Validate type and size on both client and server, and clean up failed uploads."

### Debugging

**Error analysis:** "Use the bug-fixer agent. Here's the error and stack trace: \[paste\]. Reproduce it with a failing test, find the root cause and fix it."

**Memory leak:** "This Node.js service runs out of memory after about 24 hours. Find the leak in @\[path\], fix it with proper cleanup, and add a metric that would have caught it earlier."

**Race condition:** "@\[path\] breaks when two requests hit it at once. Explain the race, then fix it with a transaction, lock or atomic operation, whichever fits. Add a test that runs concurrent requests."

### Optimization

**Slow query:** "This query takes 5+ seconds on 10,000 rows: \[paste\]. Run EXPLAIN ANALYZE, propose index or query changes, apply the best one, and show before/after timings."

**React rendering:** "@\[component\] re-renders too often. Profile it, then fix with memoization, list virtualization or state restructuring, only where the profile shows it helps."

**API latency:** "Use the performance agent on GET /tasks. Target p95 under 100 ms. Measure first, fix the biggest bottleneck, and report the numbers."

### Documentation

**API docs:** "Generate OpenAPI docs for the endpoints in @\[path\], with request/response examples, error codes, auth requirements and rate limits, plus client examples in TypeScript and Python."

**Onboarding guide:** "Write `docs/onboarding.md`: setup on macOS, Linux and Windows, architecture overview, git workflow, coding standards, how to run tests, how deploys work. Verify every command you list by running it."

**Architecture Decision Record:** "Write an ADR for moving from REST to GraphQL: context, alternatives considered, decision, consequences, rollout and rollback plan. Save it in `docs/adr/`."

### Testing

**Unit tests:** "Write unit tests for @\[path\] with \[Jest/Vitest/pytest\]. Cover edge cases, error paths and boundaries, and mock external services. Every test must assert behavior, not just run code. Report what remains untested."

**Integration tests:** "Write integration tests for the API with Supertest: success cases, validation errors, auth failures and rate limits. Use a fresh test database per suite."

**E2E tests:** "Write Playwright tests for registration: form validation, email verification, duplicate users, login afterward. Run on Chromium, Firefox and WebKit, desktop and mobile viewports."

## Advanced Techniques

### Managing Sessions and Context

There's no "save context" command, and you don't need one. Conversations are stored automatically:

```bash
claude -c    # continue the latest conversation in this directory
claude -r    # pick an older conversation to resume
```

Inside a session, `/resume` switches conversations, `/clear` starts fresh and `/compact` summarizes a long one. Durable knowledge belongs in files (`CLAUDE.md`, `PLAN.md`, `PROGRESS.md`), not in a conversation you hope to find again.

### Parallel Work with Git Worktrees

To run two Claude sessions on different features without them editing the same files, give each its own worktree:

```bash
claude --worktree
```

Each session gets an isolated checkout on its own branch, so a long refactor can run while you fix a bug in another terminal.

### Headless Mode for Scripts

`claude -p` runs a single prompt without interaction and prints the result, so you can use it in scripts and pipes:

```bash
# Explain a failing build log
cat build.log | claude -p "Explain the root cause of this failure in 3 lines"

# Batch work, one file at a time, with only the tools it needs
for f in src/legacy/*.js; do
  claude -p "Convert $f to TypeScript with strict types. Run the type checker after." \
    --allowedTools "Read,Edit,Bash(npx tsc:*)"
done
```

For large migrations, ask Claude in an interactive session to write the list of files and the per-file prompt, then run the loop.

### CI/CD with GitHub Actions

The official [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) lets anyone with write access mention `@claude` in an issue or PR to get changes, answers or a pull request.

**Quick setup:** run `/install-github-app` inside Claude Code. It installs the Claude GitHub App, stores the secret and opens a PR with the workflow.

**Manual setup:** install the [Claude GitHub App](https://github.com/apps/claude), add an `ANTHROPIC_API_KEY` secret (or `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` to use your subscription), and add this workflow:

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Then comment on any issue or PR: `@claude fix the TypeError in the user dashboard component`.

With a `prompt` input, the action runs on its own with no mention needed: on a schedule, on every PR, or on any GitHub event. Pass CLI options through `claude_args`, for example `--max-turns 5` to cap cost. Claude reads your `CLAUDE.md` on every run, so the same project rules apply in CI.

### Progressive Enhancement

Build complex features in stages and verify each one before the next:

1. "Create a profile page that shows the user's name and email."
2. "Add avatar upload and inline profile editing."
3. "Add a live activity feed to the profile page."
4. "Profile the page load and fix the slowest part."

Each stage is small enough to review properly, and you can stop at any stage with working software.

## Resources

### Official Documentation

- [Claude Code overview](https://code.claude.com/docs/en/overview.md)
- [Quickstart](https://code.claude.com/docs/en/quickstart.md)
- [Memory and CLAUDE.md](https://code.claude.com/docs/en/memory.md)
- [Subagents](https://code.claude.com/docs/en/sub-agents.md)
- [Skills](https://code.claude.com/docs/en/skills.md)
- [Hooks guide](https://code.claude.com/docs/en/hooks-guide.md)
- [MCP](https://code.claude.com/docs/en/mcp.md)
- [Headless mode](https://code.claude.com/docs/en/headless.md)
- [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)
- [Best practices](https://code.claude.com/docs/en/best-practices.md)

### Code and Community

- [Claude Code on GitHub](https://github.com/anthropics/claude-code) (issues and changelog)
- [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action)
- [Anthropic Discord](https://www.anthropic.com/discord)

### Learning

- [Claude Code 101 on Claude Academy](https://academy.claude.com/courses/claude-code-101) (free)

## Contributing

Contributions are welcome: better practices, real-world examples, corrections, new sections. Open an issue or a pull request. If you add a command or file format, link the official docs page that confirms it.
