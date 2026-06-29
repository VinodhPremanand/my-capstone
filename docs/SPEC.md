# CodeReview Bot — Formal Specification

**Version:** 1.0  
**Date:** 2026-06-29  
**Project:** AI-Powered PR Review Assistant  
**Stack:** Next.js 15 · TypeScript · Prisma · PostgreSQL · Tailwind CSS

---

## Table of Contents

1. [Requirements](#1-requirements)
2. [Technical Design](#2-technical-design)
3. [Implementation Plan](#3-implementation-plan)
4. [Scope Boundaries](#4-scope-boundaries)
5. [Success Criteria](#5-success-criteria)
6. [Grading Rubric Cross-Reference](#6-grading-rubric-cross-reference)

---

## 1. Requirements

### User Stories & Acceptance Criteria

---

#### US-01 — Automatic PR Analysis

> As a developer, I want new pull requests to be analyzed automatically so that I receive feedback without manual intervention.

**Acceptance Criteria:**

- `POST /api/webhooks/github` returns `200 { received: true }` for valid `pull_request` events with actions `opened` or `synchronize`
- HMAC-SHA256 signature (`x-hub-signature-256`) is validated against `GITHUB_WEBHOOK_SECRET` using `timingSafeEqual` before any payload processing; invalid signatures return `401`
- A `Review` record is created with `status: PENDING` immediately on valid receipt
- Analysis is triggered asynchronously; `Review.status` transitions `PENDING → IN_PROGRESS → COMPLETED` (or `FAILED` on error)
- A `synchronize` event on an existing PR creates a new `Review` (not overwriting the previous one)
- Unsupported event types (`x-github-event` other than `pull_request`) return `200` without creating any records

---

#### US-02 — Review Dashboard

> As a team lead, I want a dashboard showing all PR reviews so that I can track code quality trends across repositories.

**Acceptance Criteria:**

- Dashboard page at `/dashboard` lists reviews with: PR title, author, repository name, status badge, finding counts grouped by severity (CRITICAL / HIGH / MEDIUM / LOW / INFO), and relative timestamp
- Reviews are filterable by repository (via `RepoSelector`) and by review status
- Results are paginated at 20 per page; `Pagination` component renders prev/next and page numbers
- Empty state is shown when no reviews exist
- Page loads within 2 seconds on seeded data of 50+ reviews

---

#### US-03 — Review Detail View

> As a developer, I want to see detailed findings for a PR so that I know exactly what to fix and why.

**Acceptance Criteria:**

- Detail page at `/reviews/[id]` shows: PR title, author, branch info (`head → base`), review status, Claude-generated summary, and full findings list
- Findings are grouped and sorted: CRITICAL → HIGH → MEDIUM → LOW → INFO
- Each finding displays: severity badge, category label, title, file path with line range (`src/foo.ts:42–55`), description of the issue, and an actionable suggestion
- Suggestion text is collapsible (hidden by default, expandable on click)
- Navigating to a non-existent review ID shows a 404 page

---

#### US-04 — Rule Configuration

> As a team admin, I want to configure which analysis rules are active and at what severity so that I can tune signal-to-noise ratio.

**Acceptance Criteria:**

- Config page at `/config` lists all rules with: rule name, category badge, current severity, and enabled toggle
- Toggling a rule calls `PUT /api/rules/:id` with `{ enabled: boolean }`; change persists to DB
- Changing severity calls `PUT /api/rules/:id` with `{ severity: Severity }`; reflected immediately in the UI (optimistic update)
- Changes take effect on the next analysis run (no re-analysis of past reviews)
- Config page shows 6 default rules (2 per category: SECURITY, PERFORMANCE, STYLE)

---

#### US-05 — Repository Management

> As a team admin, I want to register repositories for tracking so that the bot monitors the right codebases.

**Acceptance Criteria:**

- Team page at `/team` allows adding a repository by `owner` + `name`
- `POST /api/repositories` with `{ owner, name }` returns `201 { repository }` on success
- Adding a duplicate `owner/name` combination returns `409 { error: "Repository already exists" }`
- Newly added repository appears immediately in `RepoSelector` on the dashboard
- `GET /api/repositories` returns all tracked repos with their review counts

---

#### US-06 — Security Scanning

> As a security engineer, I want security vulnerabilities in PRs flagged automatically so that no secrets or injection vectors slip through review.

**Acceptance Criteria:**

- The security scanner detects: hardcoded secrets (passwords, API keys, tokens in string literals), SQL injection via string concatenation, XSS via `innerHTML` or `dangerouslySetInnerHTML` without sanitization, and `eval()` usage
- CRITICAL and HIGH findings appear first in the findings list with red/orange badges
- Analysis runs automatically on every `opened` and `synchronize` PR event — no manual trigger required
- False-positive guard: reading from `process.env` does NOT trigger a hardcoded secret finding
- Security scanner produces findings with exact file path and line numbers

---

## 2. Technical Design

### 2a. Data Model

```mermaid
erDiagram
    Repository ||--o{ Review : "has"
    Review ||--o{ Finding : "contains"
    Finding }o--o| Rule : "triggered by"
    User }o--o{ Repository : "UserRepository (join)"

    Repository {
        string  id          PK
        int     githubId    UK
        string  owner
        string  name
        string  fullName    UK
        int     webhookId
        datetime createdAt
        datetime updatedAt
    }

    Review {
        string   id            PK
        int      prNumber
        string   prTitle
        string   prUrl
        string   author
        string   baseBranch
        string   headBranch
        enum     status
        string   summary
        string   repositoryId  FK
        datetime createdAt
        datetime completedAt
    }

    Finding {
        string   id          PK
        enum     category
        enum     severity
        string   title
        string   description
        string   filePath
        int      lineStart
        int      lineEnd
        string   suggestion
        string   reviewId    FK
        string   ruleId      FK
        datetime createdAt
    }

    Rule {
        string   id          PK
        string   name        UK
        string   description
        enum     category
        enum     severity
        bool     enabled
        string   pattern
        datetime createdAt
        datetime updatedAt
    }

    User {
        string   id              PK
        string   githubUsername  UK
        string   email           UK
        enum     role
        datetime createdAt
    }
```

**Enums:**

| Enum | Values |
|---|---|
| `ReviewStatus` | `PENDING` \| `IN_PROGRESS` \| `COMPLETED` \| `FAILED` |
| `FindingCategory` | `SECURITY` \| `PERFORMANCE` \| `STYLE` |
| `Severity` | `CRITICAL` \| `HIGH` \| `MEDIUM` \| `LOW` \| `INFO` |
| `UserRole` | `ADMIN` \| `MEMBER` \| `VIEWER` |

**Key relationships:**

- `Repository` → `Review[]` → `Finding[]` (cascade chain)
- `Finding` → `Rule` (optional FK — dynamic findings have no rule)
- `User` ↔ `Repository` via `UserRepository` join table (`@@id([userId, repositoryId])`)

---

### 2b. API Contracts

#### `POST /api/webhooks/github`

| | Detail |
|---|---|
| **Auth** | HMAC-SHA256 via `x-hub-signature-256` header |
| **Request** | Raw GitHub PR webhook payload |
| **Success** | `200 { "received": true }` |
| **Auth failure** | `401 { "error": "Invalid signature" }` |
| **Bad event** | `400 { "error": "Unsupported event type" }` |

#### `GET /api/reviews`

| | Detail |
|---|---|
| **Query params** | `page` (default 1), `limit` (default 20), `repositoryId?`, `status?` |
| **Response** | `{ data: ReviewSummary[], total, page, limit }` |
| **ReviewSummary** | `id, prNumber, prTitle, prUrl, author, status, summary, repository { owner, name }, findingCounts { CRITICAL, HIGH, MEDIUM, LOW, INFO }, createdAt, completedAt` |

#### `GET /api/reviews/:id`

| | Detail |
|---|---|
| **Response** | Full `Review` + `findings[]` + `repository` |
| **Not found** | `404 { "error": "Review not found" }` |

#### `GET /api/repositories`

| | Detail |
|---|---|
| **Response** | `{ data: [{ id, owner, name, fullName, _count: { reviews } }] }` |

#### `POST /api/repositories`

| | Detail |
|---|---|
| **Request body** | `{ "owner": string, "name": string }` (Zod validated) |
| **Success** | `201 { repository }` |
| **Duplicate** | `409 { "error": "Repository already exists" }` |
| **Validation** | `400 { "error": "...", "issues": [...] }` |

#### `GET /api/rules`

| | Detail |
|---|---|
| **Query params** | `category?`, `enabled?` |
| **Response** | `{ data: Rule[] }` |

#### `PUT /api/rules/:id`

| | Detail |
|---|---|
| **Request body** | `{ "enabled"?: boolean, "severity"?: Severity }` |
| **Success** | `200 { rule }` |
| **Not found** | `404 { "error": "Rule not found" }` |

---

### 2c. Component Tree

```
app/
├── dashboard/page.tsx
│   ├── <RepoSelector repositories={repos} selected={repoId} onChange={setRepoId} />
│   ├── <ReviewCard key={r.id} review={r} onClick={() => router.push(`/reviews/${r.id}`)} />
│   │     └── <SeverityBadge severity={s} size="sm" />  (per severity count)
│   └── <Pagination page={page} total={total} limit={20} onChange={setPage} />
│
├── reviews/[id]/page.tsx
│   ├── <StatusBadge status={review.status} />
│   ├── <SeverityBadge severity={s} />
│   └── <FindingsList findings={findings} groupBy="severity" />
│         └── <SeverityBadge severity={f.severity} size="sm" />
│
├── config/page.tsx
│   └── <RuleConfig key={r.id} rule={r} onToggle={handleToggle} onSeverityChange={handleSeverity} />
│         └── <SeverityBadge severity={r.severity} size="sm" />
│
└── team/page.tsx
    └── <RepoSelector repositories={repos} selected={repoId} onChange={setRepoId} />
```

**Component Props Reference:**

| Component | Props |
|---|---|
| `ReviewCard` | `review: ReviewSummary`, `onClick?: () => void` |
| `FindingsList` | `findings: Finding[]`, `groupBy?: 'severity' \| 'category'` |
| `SeverityBadge` | `severity: Severity`, `size?: 'sm' \| 'md'` |
| `StatusBadge` | `status: ReviewStatus` |
| `RuleConfig` | `rule: Rule`, `onToggle: (id, enabled) => void`, `onSeverityChange: (id, severity) => void` |
| `RepoSelector` | `repositories: Repository[]`, `selected?: string`, `onChange: (id) => void` |
| `Pagination` | `page: number`, `total: number`, `limit: number`, `onChange: (page) => void` |

---

### 2d. Analysis Engine Flow

```
GitHub Webhook (POST /api/webhooks/github)
    │
    ▼
HMAC Signature Validation
    │ valid
    ▼
Upsert Repository + Create Review (PENDING)
    │
    ▼  [async]
runAnalysis(review, files)
    ├── GitHub MCP → fetchPRFiles(owner, repo, prNumber) → FileDiff[]
    ├── runSecurityScan(diffs)   → Finding[]  (injection, XSS, secrets)
    ├── runPerformanceScan(diffs) → Finding[] (N+1, missing await, SELECT *)
    ├── runStyleScan(diffs)      → Finding[]  (naming, complexity, magic numbers)
    ├── prisma.finding.createMany(allFindings)
    ├── Claude API → generateSummary(findings) → Review.summary
    └── prisma.review.update({ status: COMPLETED, completedAt: now() })
```

---

### 2e. Testing Strategy

**Frameworks:** Vitest (unit + integration), React Testing Library (components), `@vitest/coverage-v8`

**Coverage target:** ≥ 80% lines / functions / branches — enforced via `vitest.config.ts` thresholds; CI job fails below threshold.

**Fixture location:** `src/__tests__/fixtures/` — sample PR diffs (positive and negative cases) and raw webhook payloads.

**Co-location rule:** `foo.ts` lives next to `foo.test.ts`.

#### Unit Tests — Analysis Engine

| File | Should Flag | Should NOT Flag |
|---|---|---|
| `security.test.ts` | `password = "secret"`, `eval(x)`, `innerHTML = data`, SQL string concat | `process.env.DB_PASS`, parameterized Prisma query |
| `performance.test.ts` | `await prisma.user.findUnique()` inside `for` loop, missing `await` on DB call | `await Promise.all(ids.map(...))`, single query outside loop |
| `style.test.ts` | 60-line function, variable named `x`, magic number `86400` | `const SECONDS_PER_DAY = 86400`, short well-named functions |

#### Integration Tests — API Routes (real `DATABASE_URL_TEST` PostgreSQL DB)

| Endpoint | Test Cases |
|---|---|
| `POST /api/webhooks/github` | Valid HMAC → 200; invalid HMAC → 401; non-PR event → 200 ignored |
| `GET /api/reviews` | Pagination params; filter by `repositoryId`; filter by `status` |
| `GET /api/reviews/:id` | Returns findings array; 404 for unknown id |
| `POST /api/repositories` | Creates new repo; 409 on duplicate `fullName` |
| `PUT /api/rules/:id` | Toggles enabled; changes severity; 404 for unknown id |

#### Component Tests — React Testing Library

| Component | Test Cases |
|---|---|
| `ReviewCard` | Renders `prTitle`, author, finding count badges; click fires `onClick` |
| `FindingsList` | CRITICAL findings first; empty state renders; suggestion collapses/expands on click |
| `SeverityBadge` | Correct color class per severity level; correct size class (`sm` vs `md`) |
| `RuleConfig` | Toggle fires `onToggle(id, boolean)`; dropdown fires `onSeverityChange(id, severity)` |
| `RepoSelector` | Renders all repo options; `onChange` fires with selected id |

---

### 2f. Security Considerations

#### Webhook Authentication
- Compute HMAC-SHA256 over the **raw request body** using `GITHUB_WEBHOOK_SECRET`
- Compare result against `x-hub-signature-256` header using `crypto.timingSafeEqual` — prevents timing attacks
- Reject with `401` before parsing or processing the payload body

#### Input Validation
- All API request bodies: Zod `.parse()` before any DB operation — validation errors return `400` with issue list
- Route params (`:id`): validated as cuid string pattern before Prisma query
- Webhook payload: shape-validated against expected GitHub PR event schema after HMAC passes

#### Database Security
- Prisma parameterized queries throughout — `$queryRawUnsafe` is banned
- `DATABASE_URL` in env only — never hardcoded in source files

#### CORS & Security Headers (`next.config.ts`)
```
Access-Control-Allow-Origin: ${NEXT_PUBLIC_APP_URL}   (production only)
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
```

#### Secrets Management
- `.env.local` for local development — never committed
- `.gitignore` includes `.env*` except `.env.example`
- `GITHUB_TOKEN` scoped to `repo:read` — minimum required GitHub permissions
- No secrets logged — analysis engine strips env var values from finding output

#### Rate Limiting
- Webhook endpoint uses basic IP-based rate limiting to prevent DoS replay attacks

---

### 2g. MCP Integration Plan

**Server:** `@modelcontextprotocol/server-github` (official MCP server)

**`.mcp.json` structure:**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**Tools used by the analysis engine:**

| MCP Tool | Used For |
|---|---|
| `get_pull_request_files` | Fetch changed file diffs for a PR → fed to all three scanners |
| `get_pull_request` | Fetch PR metadata (title, author, base/head branches) |
| `get_file_contents` | Fetch full file content for deeper context on a specific finding |

**`src/lib/github/client.ts` interface:**
```ts
fetchPRFiles(owner: string, repo: string, prNumber: number): Promise<FileDiff[]>
fetchPRMeta(owner: string, repo: string, prNumber: number): Promise<PRMeta>
```

**`/analyze-pr` custom command flow:**
1. Claude Code reads `.mcp.json` and starts the GitHub MCP server
2. `get_pull_request_files` fetches diffs for the given PR number
3. `get_pull_request` fetches PR metadata (title, author, branches)
4. `runAnalysis()` runs all three scanners against the diffs
5. Findings printed to terminal grouped CRITICAL → HIGH → MEDIUM → LOW → INFO

---

## 3. Implementation Plan

Phases follow bottom-up build order. Each phase corresponds to a git commit (capstone deliverable).

| # | Phase | Key Deliverables | Est. |
|---|---|---|---|
| 1 | **Project Bootstrap** | Next.js 15 init, TypeScript strict config, Tailwind, Prisma init, `.gitignore`, `.env.example` | 1 hr |
| 2 | **Data Model** | `prisma/schema.prisma` (5 models + enums), initial migration, `prisma/seed.ts` with fixtures | 2–3 hrs |
| 3 | **API Endpoints** | 7 route handlers in `src/app/api/`, Zod schemas, HMAC webhook auth, Prisma queries | 3–4 hrs |
| 4 | **Analysis Engine** | `src/lib/analysis/security.ts`, `performance.ts`, `style.ts`, orchestrator `index.ts`, Claude API summary | 4–5 hrs |
| 5 | **Frontend** | 7 components in `src/components/`, 4 pages wired to API, Tailwind styling, `cn()` utility | 4–5 hrs |
| 6 | **Tests** | Vitest unit tests (analysis engine), integration tests (API routes), RTL tests (components), 80%+ coverage enforced | 3–4 hrs |
| 7 | **CI/CD + MCP + Commands** | `.github/workflows/ci.yml` (jobs: test → build → security → deploy; triggers: push to `main`, PR targeting `main`), `.mcp.json`, `.claude/commands/` (3 commands), `src/lib/github/client.ts` | 1–2 hrs |
| 8 | **Documentation** | `README.md`, `docs/API.md`, `docs/SECURITY-AUDIT.md`, this `docs/SPEC.md` | 1–2 hrs |
| | **Total** | | **~19–26 hrs** |

### Git Commit Sequence (Layer-by-Layer)

```
chore: initialize project with Next.js 15, TypeScript, Tailwind
feat(db): add Prisma schema — Repository, Review, Finding, Rule, User
feat(api): add webhook handler and REST endpoints
feat(analysis): add security, performance, and style scanners
feat(ui): add dashboard, review detail, config, and team pages
test: add unit and integration tests — 80%+ coverage
ci: add GitHub Actions workflow, MCP config, and custom commands
docs: add SPEC, API docs, security audit, and README
```

> These commits must not be squashed or reordered — the layered history is a graded deliverable.

---

## 4. Scope Boundaries

### What This Project Does NOT Include

| Exclusion | Rationale |
|---|---|
| OAuth / social login | Auth is out of scope; webhook security handled via HMAC; API key for internal routes |
| Real-time updates (WebSocket / SSE) | UI polls or page-refreshes; complexity not justified for this use case |
| Automated PR comment posting | Read-only analysis; writing back to GitHub PRs is out of scope |
| Non-GitHub VCS providers | GitHub-only; no GitLab, Bitbucket, Azure DevOps |
| Raw diff / full file storage in DB | Findings only stored; diff content is transient during analysis |
| Multi-tenant billing or per-seat pricing | Single-team deployment; no subscription management |
| AI model fine-tuning | Claude API used only for generating human-readable summaries |
| Auto-fix application | Suggestions are advisory; no automated code changes |

### DO NOT Rules for Implementation

- Do NOT add abstractions beyond what the task requires
- Do NOT use `any` in TypeScript — `unknown` + type guards at boundaries
- Do NOT skip HMAC validation on incoming webhook payloads
- Do NOT commit `.env`, `.env.local`, or any file containing secrets
- Do NOT store raw PR diffs or full file contents in the database
- Do NOT post comments back to GitHub PRs automatically
- Do NOT squash or reorder the layered git commits
- Do NOT add error handling for internal scenarios that cannot happen — validate only at system boundaries

---

## 5. Success Criteria

### Functional Verification Checklist

- [ ] `npx prisma migrate dev` applies all migrations with no errors
- [ ] `npx prisma db seed` populates DB; dashboard shows seeded reviews and findings
- [ ] Sending a test webhook with a valid HMAC signature creates a Review that transitions `PENDING → COMPLETED`
- [ ] Sending a webhook with an invalid HMAC returns `401`; no DB record created
- [ ] Dashboard repo filter narrows review list correctly
- [ ] Dashboard status filter narrows review list correctly
- [ ] Pagination navigates correctly across pages of reviews
- [ ] Review detail page shows all findings sorted CRITICAL → INFO
- [ ] Collapsible suggestion expands/collapses on click
- [ ] Rule toggle on Config page persists across page refresh
- [ ] Severity dropdown change on Config page persists to DB
- [ ] Adding a new repo via Team page appears in dashboard filter
- [ ] Adding a duplicate repo returns 409 with clear error message
- [ ] `/analyze-pr <number>` custom command prints findings grouped by severity

### Quality Gates

- [ ] `vitest run --coverage` passes with ≥ 80% lines, functions, and branches
- [ ] `next build` completes with zero TypeScript errors
- [ ] CI GitHub Actions workflow runs all jobs green on push to `main`
- [ ] No CRITICAL findings in `docs/SECURITY-AUDIT.md` left unresolved

### Documentation Completeness

- [ ] `README.md` covers: project overview, prerequisites, local setup, env vars, running tests, and CI badge
- [ ] `docs/API.md` documents all 7 endpoints with request/response examples and error codes
- [ ] `docs/SECURITY-AUDIT.md` contains a timestamped findings report with remediation status for each finding
- [ ] `docs/SPEC.md` (this document) is complete with all 5 required sections and rubric cross-reference

---

## 6. Grading Rubric Cross-Reference

| Requirement | Minimum | This Project | Location |
|---|---|---|---|
| REST API endpoints | 5+ | **7 endpoints** (webhook, reviews ×2, repos ×2, rules ×2) | `src/app/api/**` |
| Database tables (related) | 3+ | **5 tables** with FK relationships and a join table | `prisma/schema.prisma` |
| Frontend components | 5+ | **7 components** (ReviewCard, FindingsList, SeverityBadge, StatusBadge, RuleConfig, RepoSelector, Pagination) | `src/components/` |
| Test coverage | 80%+ | Enforced via `vitest.config.ts` coverage thresholds | `coverage/` report |
| Specification document | 5-phase spec | **This document** — Requirements, Technical Design, Implementation Plan, Scope Boundaries, Success Criteria | `docs/SPEC.md` |
| CI/CD configuration | GitHub Actions | test → build → security → deploy pipeline | `.github/workflows/ci.yml` |
| Security audit | Completed + findings fixed | Timestamped report with remediation notes | `docs/SECURITY-AUDIT.md` |
| Documentation | README + API docs | `README.md` (setup, usage, architecture) + `docs/API.md` (all endpoints) | root + `docs/` |
| CLAUDE.md + custom commands | Project conventions + 3 commands | `analyze-pr`, `seed-db`, `audit-security` | `CLAUDE.md` + `.claude/commands/` |
| MCP integration | At least 1 server | GitHub MCP server for PR file diff access | `.mcp.json` |
