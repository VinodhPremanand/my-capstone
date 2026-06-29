# CLAUDE.md — CodeReview Bot

## Project Description

CodeReview Bot is an AI-Powered PR Review Assistant. It receives GitHub webhook events for new pull requests and runs automated analysis across three dimensions:

- **Security** — injection patterns, XSS vectors, hardcoded secrets
- **Performance** — N+1 query patterns, missing indexes
- **Style** — naming conventions, cyclomatic complexity, code conventions

Findings are stored in PostgreSQL and surfaced through a React/Next.js dashboard. The GitHub MCP server provides PR file diff access during analysis.

**Stack:** Next.js 15 (App Router), TypeScript (strict), Prisma, PostgreSQL, Tailwind CSS

---

## Required Deliverables

| Deliverable | Location | Status |
|---|---|---|
| Specification (5-phase) | `docs/SPEC.md` | |
| API endpoints (5+) | `src/app/api/**` | |
| DB tables (3+, related) | `prisma/schema.prisma` | |
| Frontend components (5+) | `src/components/` | |
| Test coverage 80%+ | `coverage/` report | |
| CI/CD pipeline | `.github/workflows/ci.yml` | |
| Security audit | `docs/SECURITY-AUDIT.md` | |
| MCP config | `.mcp.json` | |
| README | `README.md` | |
| API docs | `docs/API.md` | |
| Custom commands (3) | `.claude/commands/` | |
| Layered git history | git log | |

---

## Architecture

```
src/
  app/
    api/
      webhooks/github/route.ts   ← POST /api/webhooks/github
      reviews/route.ts           ← GET /api/reviews
      reviews/[id]/route.ts      ← GET /api/reviews/:id
      repositories/route.ts      ← GET, POST /api/repositories
      rules/route.ts             ← GET, PUT /api/rules
    dashboard/page.tsx
    config/page.tsx
    reviews/[id]/page.tsx
    team/page.tsx
  components/
    ReviewCard.tsx
    FindingsList.tsx
    SeverityBadge.tsx
    RuleConfig.tsx
    RepoSelector.tsx
  lib/
    analysis/
      security.ts        ← injection, XSS, hardcoded secrets detection
      performance.ts     ← N+1 queries, missing index flags
      style.ts           ← naming, complexity, convention checks
    github/
      client.ts          ← GitHub MCP client wrapper
    prisma.ts            ← Prisma client singleton
prisma/
  schema.prisma          ← Repository, Review, Finding, Rule, User tables
.github/
  workflows/
    ci.yml               ← test → build → security audit → deploy
.claude/
  commands/
    analyze-pr.md
    seed-db.md
    audit-security.md
.mcp.json
docs/
  SPEC.md
  API.md
  SECURITY-AUDIT.md
```

### Database Schema (Prisma)

Five related models:
- `Repository` — tracked GitHub repos
- `Review` — one review per PR event (belongs to Repository)
- `Finding` — individual analysis result (belongs to Review)
- `Rule` — configurable analysis rules with severity levels
- `User` — team members with repo access

Relationships: `Repository` → `Review[]` → `Finding[]`

### API Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/webhooks/github` | Receive PR events, trigger analysis |
| GET | `/api/reviews` | List all reviews with pagination |
| GET | `/api/reviews/:id` | Review detail with findings |
| GET, POST | `/api/repositories` | List repos / add a repo |
| GET, PUT | `/api/rules` | List rules / update rule config |

---

## Coding Conventions

### Naming
- **Files/folders:** `kebab-case` (e.g., `review-card.tsx`, `security-scanner.ts`)
- **React components:** `PascalCase` export, `PascalCase.tsx` filename
- **Functions/variables:** `camelCase`
- **Prisma models:** `PascalCase`
- **Constants:** `SCREAMING_SNAKE_CASE`
- **API routes:** always `route.ts` (Next.js App Router)

### TypeScript
- `"strict": true` — no exceptions, no `@ts-ignore`
- No `any` — use `unknown` + type guards at system boundaries (webhook payloads, external API responses)
- `type` for plain data shapes; `interface` for extensible contracts
- **Zod** for all external input validation (webhook bodies, API request bodies)

### API Route Handlers
- Always return `NextResponse.json(data, { status: N })`
- Status codes: `400` validation, `401` auth, `404` not found, `500` unexpected
- Validate GitHub webhook HMAC signature before any processing

### Tailwind
- No inline `style` props — Tailwind classes only
- Use `cn()` (clsx + twMerge) for conditional class composition

### Comments
- Only when WHY is non-obvious (hidden constraint, workaround, subtle invariant)
- No docstrings on self-evident functions; no block comment headers

---

## Testing Strategy

- **Framework:** Vitest (unit + integration), React Testing Library (components)
- **Coverage target:** 80%+ enforced in CI via `vitest run --coverage`
- **Unit tests:** Each analysis scanner (`security.ts`, `performance.ts`, `style.ts`) tested against fixture diffs
- **Integration tests:** API route handlers tested against a real test PostgreSQL DB (`DATABASE_URL_TEST`)
- **Component tests:** All 5+ components tested for render, props, and user interaction
- **Fixtures:** `src/__tests__/fixtures/` — sample PR diffs and webhook payloads
- **Co-location:** `foo.ts` lives next to `foo.test.ts`

---

## Custom Commands

Located in `.claude/commands/`:

### `analyze-pr.md`
Fetch a PR by number via the GitHub MCP server, run the full analysis engine against its diff, and print findings grouped by severity (critical → high → medium → low).

### `seed-db.md`
Run `prisma db seed` to populate the local database with test fixtures: sample repositories, reviews, and findings for UI development and manual testing.

### `audit-security.md`
Run the security scanner against the current codebase, fix any findings, and update `docs/SECURITY-AUDIT.md` with a timestamped report including findings and remediation notes.

---

## MCP Integration

`.mcp.json` configures the GitHub MCP server. The analysis engine uses it to fetch PR file diffs via:

```
GET /repos/{owner}/{repo}/pulls/{pull_number}/files
```

Auth is provided by the `GITHUB_TOKEN` environment variable. Do not hardcode tokens.

---

## Git Commit Strategy

Commits must follow bottom-up layer order to demonstrate deliberate, layer-by-layer development:

```
chore: initialize project with Next.js 15, TypeScript, Tailwind
feat(db): add Prisma schema — Repository, Review, Finding, Rule, User
feat(api): add webhook handler and REST endpoints
feat(analysis): add security, performance, and style scanners
feat(ui): add dashboard, review detail, config, and team pages
test: add unit and integration tests — 80%+ coverage
ci: add GitHub Actions workflow
docs: add SPEC, API docs, security audit, README
```

Do not squash or reorder these commits. The history is a capstone deliverable.

---

## Scope Boundaries

This project does NOT include:

- **OAuth or social login** — webhook auth uses HMAC signature validation only
- **Real-time push** (WebSockets, SSE) — the UI polls or page-refreshes for updates
- **Non-GitHub VCS providers** — no GitLab, Bitbucket, Azure DevOps support
- **Automated PR comment posting or auto-fix** — findings are display-only in the UI
- **Multi-tenant billing or per-seat pricing** — single-team deployment only
- **AI model fine-tuning** — Claude API is used only for generating human-readable finding summaries

### DO NOT

- Do NOT add features, refactor, or introduce abstractions beyond what the task requires
- Do NOT implement real-time WebSocket or SSE updates — polling only
- Do NOT post comments back to GitHub PRs automatically — read-only analysis
- Do NOT store raw PR diffs or full file contents in the database — store findings only
- Do NOT skip HMAC signature validation on incoming webhook payloads
- Do NOT commit `.env`, `.env.local`, or any file containing secrets
- Do NOT use `any` in TypeScript — use `unknown` with type guards at boundaries
- Do NOT squash or reorder the layered git commits — history is a capstone deliverable
- Do NOT add error handling for scenarios that cannot happen — validate only at system boundaries (webhook input, API request bodies)

---

## Environment Variables

```
DATABASE_URL=          # PostgreSQL connection string (production)
DATABASE_URL_TEST=     # PostgreSQL connection string (test DB)
GITHUB_TOKEN=          # GitHub personal access token for MCP server
GITHUB_WEBHOOK_SECRET= # HMAC secret for webhook signature validation
```

Never commit `.env` files. Use `.env.local` for local development.
