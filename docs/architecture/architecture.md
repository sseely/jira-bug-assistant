# Jira Bug Assistant — Architecture Planning

## Overview

An agent system that triages incoming bugs, gathers missing information, detects duplicates, and in the best case produces a PR with a failing test + fix.

**Current focus:** GitHub Issues
**Future:** Jira, potentially others

---

## 1. Domain Model

### Core Entities

```
Issue
├── id: string
├── source: "github" | "jira"
├── title: string
├── body: string
├── reporter: string
├── created: timestamp
├── updated: timestamp
├── labels: string[]
├── comments: Comment[]
└── linkedPRs: string[]

TriageFacts
├── version: string | null
├── reproSteps: string | null
├── expectedBehavior: string | null
├── actualBehavior: string | null
├── confidence: Record<field, "explicit" | "inferred" | "missing">
└── inferredFrom: Record<field, source[]>  # where we got inferred data

TriageResult
├── issueId: string
├── duplicateOf: string | null           # suspected duplicate
├── facts: TriageFacts
├── missingInfo: string[]                 # what we still need
├── suggestedQuestions: string[]          # to ask reporter
├── developerBrief: string                # handoff notes for dev + AI
├── testCase: TestCase | null             # if we could write one
├── proposedFix: ProposedFix | null       # if we could write one
└── tokenUsage: TokenUsage

TestCase
├── filePath: string
├── code: string
├── reproStatus: "fails_as_expected" | "passes_unexpectedly" | "error"
└── errorOutput: string | null

ProposedFix
├── files: FileChange[]
├── testStatus: "passes" | "fails" | "not_run"
└── prUrl: string | null

TokenUsage
├── inputTokens: number
├── outputTokens: number
├── estimatedCost: number
└── budgetRemaining: number
```

---

## 2. Integration Interfaces

### Issue Tracker

```typescript
interface IssueTracker {
  // Identity
  readonly type: "github" | "jira";

  // Read
  getIssue(id: string): Promise<Issue>;
  searchIssues(query: SearchQuery): Promise<Issue[]>;  // for duplicate detection

  // Write
  addComment(issueId: string, body: string): Promise<void>;
  addLabels(issueId: string, labels: string[]): Promise<void>;
  linkPR(issueId: string, prUrl: string): Promise<void>;

  // Events (for trigger mode)
  onIssueCreated?(handler: (issue: Issue) => void): void;
  onIssueUpdated?(handler: (issue: Issue) => void): void;
}
```

### Documentation Source

```typescript
interface DocSource {
  readonly type: "confluence" | "github-pages" | "markdown" | "tickets";

  search(query: string): Promise<DocResult[]>;
  getContent(id: string): Promise<string>;
}

interface DocResult {
  id: string;
  title: string;
  snippet: string;
  relevance: number;
  source: DocSource["type"];
}
```

### Notification Channel

```typescript
interface NotificationChannel {
  readonly type: "slack" | "email" | "issue-comment";

  notify(message: Notification): Promise<NotificationResult>;
  awaitResponse?(notificationId: string, timeout: number): Promise<HumanResponse | null>;
}

interface Notification {
  type: "duplicate_suspected" | "info_needed" | "review_requested" | "pr_ready";
  issueId: string;
  summary: string;
  actions?: Action[];  // buttons/options for human to respond
}
```

### Source Control

```typescript
interface SourceControl {
  readonly type: "github";  // gitlab later?

  getFile(path: string, ref?: string): Promise<string>;
  listFiles(pattern: string): Promise<string[]>;
  createBranch(name: string, from: string): Promise<void>;
  commitFiles(branch: string, files: FileChange[], message: string): Promise<string>;
  createPR(branch: string, base: string, title: string, body: string): Promise<string>;
  runTests(ref: string): Promise<TestRunResult>;  // trigger CI, get results
}
```

---

## 2a. Issue Sync Strategy

### Overview

Three mechanisms ensure no issues are missed:

1. **Initial seed** — Bulk import all existing issues on first run
2. **Webhooks** — Real-time notification of new/updated issues
3. **Periodic sync** — Catch anything webhooks missed (network blips, downtime)

### Sync State

```typescript
interface SyncState {
  lastSyncTime: string;  // ISO8601, UTC (e.g., "2024-03-15T08:00:00Z")
}
```

- **Initial value:** `"2000-01-01T00:00:00Z"` (predates GitHub and Jira)
- On first run, this causes a full historical sync
- After each sync, update to current time

### Sync Schedule

| Trigger | When |
|---------|------|
| Startup | Immediately on agent start |
| Scheduled | Every 4 hours: 00:00, 04:00, 08:00, 12:00, 16:00, 20:00 UTC |

### Sync Query Window

To handle clock drift and edge cases, query for issues updated since `lastSyncTime - 1 hour`:

```typescript
function getSyncWindow(lastSync: string): string {
  const last = new Date(lastSync);
  last.setHours(last.getHours() - 1);  // 1 hour overlap
  return last.toISOString();
}
```

This means some issues get re-processed, but the system is idempotent—re-embedding an unchanged issue is a no-op.

### Flow

```mermaid
flowchart TD
    A[Agent Starts] --> B[Load lastSyncTime]
    B --> C[Sync issues since lastSyncTime - 1hr]
    C --> D[Process each issue]
    D --> E[Update lastSyncTime to now]
    E --> F[Listen for webhooks]
    F --> G{Webhook received?}
    G -->|Yes| H[Process issue immediately]
    H --> F
    G -->|No, 4hr interval| C
```

---

## 3. Agent Workflow

### State Machine

```mermaid
stateDiagram-v2
    [*] --> ISSUE_RECEIVED

    ISSUE_RECEIVED --> CHECK_DUPLICATE

    CHECK_DUPLICATE --> AWAIT_HUMAN_DUPE: duplicate found
    CHECK_DUPLICATE --> EXTRACT_FACTS: no duplicate

    AWAIT_HUMAN_DUPE --> DONE_DUPLICATE: confirmed
    AWAIT_HUMAN_DUPE --> EXTRACT_FACTS: rejected

    EXTRACT_FACTS --> ASSESS_FACTS

    ASSESS_FACTS --> REQUEST_INFO: missing critical
    ASSESS_FACTS --> GATHER_DOCS: sufficient

    REQUEST_INFO --> AWAIT_UPDATE
    AWAIT_UPDATE --> EXTRACT_FACTS: issue updated

    GATHER_DOCS --> WRITE_DEV_BRIEF

    WRITE_DEV_BRIEF --> WRITE_TEST

    WRITE_TEST --> DONE_BRIEF: can't write test
    WRITE_TEST --> VERIFY_TEST: test written

    VERIFY_TEST --> DONE_BRIEF_TEST: doesn't fail as expected
    VERIFY_TEST --> WRITE_FIX: fails as expected

    WRITE_FIX --> DONE_BRIEF_TEST: can't fix
    WRITE_FIX --> VERIFY_FIX: fix written

    VERIFY_FIX --> DONE_BRIEF_TEST: tests fail
    VERIFY_FIX --> CREATE_PR: tests pass

    CREATE_PR --> DONE_FULL

    DONE_DUPLICATE --> [*]
    DONE_BRIEF --> [*]
    DONE_BRIEF_TEST --> [*]
    DONE_FULL --> [*]
```

### Branching Strategy

When creating tests or fixes, the agent creates a dedicated branch:

```
fix/<issue-tracker>-<issue-id>

Examples:
  fix/github-1234
  fix/jira-PROJ-567
```

- Branch created from default branch (main/master)
- All commits for this issue go on this branch
- PR targets the default branch
- If agent restarts (e.g., after info update), it reuses the existing branch if present

### Exit Points (all valid outcomes)

1. **Duplicate confirmed** — issue closed/linked, no further work
2. **Awaiting info** — comment posted, will re-trigger on update
3. **Brief only** — couldn't write test, but dev has structured handoff
4. **Brief + test** — dev has failing test on `fix/<tracker>-<id>` branch
5. **Full PR** — test + fix ready for review on `fix/<tracker>-<id>` branch

---

## 4. Cost Control Strategy

### Token Budget Per Issue

```typescript
interface BudgetConfig {
  maxInputTokensPerIssue: number;    // e.g., 100k
  maxOutputTokensPerIssue: number;   // e.g., 20k
  maxCostPerIssue: number;           // e.g., $0.50

  // Per-phase limits (optional, for fine-grained control)
  phaseBudgets?: {
    duplicateCheck: Budget;
    factExtraction: Budget;
    docSearch: Budget;
    testGeneration: Budget;
    fixGeneration: Budget;
  };
}
```

### Budget Enforcement

- Track cumulative usage across all LLM calls for an issue
- Before each phase, check remaining budget
- If budget exhausted: save state, create handoff brief with "stopped due to budget"
- Log all usage for analysis

### Cost-Saving Tactics

1. **Duplicate check first** — cheapest exit path
2. **Cache doc searches** — same project docs don't change often
3. **Smaller models for classification** — use Haiku for "is this a duplicate?" yes/no
4. **Truncate issue history** — don't send 200 comments, summarize
5. **Fail fast** — if test can't be written after N attempts, stop

---

## 4a. Vector Store (Duplicate Detection)

### Purpose

Store embeddings of all issues to enable semantic duplicate detection. When a new issue arrives, embed it and find nearest neighbors.

### Storage Options

| Option | Use When | Trade-offs |
|--------|----------|------------|
| **Weaviate** | Pure vector search, self-hosted or cloud | Full-featured, good filtering, more infra |
| **Pinecone** | Pure vector search, managed service | Zero ops, pay-per-use, vendor lock-in |
| **PostgreSQL + pgvector** | Need relational data alongside vectors | Single DB, familiar ops, slower at scale |

**Decision:** Start with Weaviate or Pinecone (defer choice until we know deployment model). Fall back to pgvector if we discover relational needs.

### Schema

```typescript
interface IssueEmbedding {
  id: string;                    // e.g., "github:owner/repo:1234"
  source: "github" | "jira";
  repo: string;                  // owner/repo or project key
  issueNumber: string;
  title: string;
  embedding: number[];           // vector from embedding model
  status: "open" | "closed";
  created: timestamp;
  updated: timestamp;
}
```

### Embedding Strategy

- **Model:** `bge-m3` (1024 dimensions, multilingual, Apache 2.0)
  - Handles English + Spanish with cross-lingual matching (Spanish bug finds English duplicate)
  - ~25-40 embeddings/second on M2 Max CPU
  - Convert to CoreML during project setup for better Apple Silicon performance
- **Input:** Concatenate `title + body` (truncated to model limit)
- **Update:** Re-embed on issue update if title/body changed significantly
- **Query:** Embed new issue, find top-k nearest neighbors, filter by configured repos

### Local Embedding Setup

During project initialization:

```bash
# Install dependencies
pip install sentence-transformers coremltools

# Download and convert model (run in background, ~10-15 min)
python scripts/convert_embedding_model.py --model BAAI/bge-m3 --output models/bge-m3-coreml
```

The converted model lives in `models/` (gitignored). CI/production environments use the PyTorch version with MPS backend.

### Duplicate Detection Flow

```mermaid
flowchart LR
    A[New Issue] --> B[Generate Embedding]
    B --> C[Query Vector Store]
    C --> D{Similarity > Threshold?}
    D -->|Yes| E[Return Candidate Duplicates]
    D -->|No| F[No Duplicates Found]
    E --> G[LLM Validates Top Candidates]
    G --> H[Human Confirms via Slack]
```

### Thresholds

- **Similarity threshold:** ~0.85 cosine similarity (tunable)
- **Max candidates:** Return top 3 matches above threshold
- **LLM validation:** Use Haiku to compare issue pairs, cheap sanity check before bothering human

---

## 5. MVP Scope

### Phase 1: Info Gathering (no code generation)

- [ ] GitHub Issues integration (read issues, post comments)
- [ ] Fact extraction (version, repro, expected, actual)
- [ ] Request missing info via issue comment
- [ ] Slack notification when human review needed
- [ ] Basic duplicate detection (keyword/embedding search)
- [ ] Developer brief generation
- [ ] Token tracking (no enforcement yet)

### Phase 2: Documentation Search

- [ ] Markdown files in repo
- [ ] GitHub Pages (if present)
- [ ] Use case tickets (search existing issues)
- [ ] Confluence (if configured)

### Phase 3: Test Generation

- [ ] Analyze codebase for test patterns
- [ ] Generate failing test from repro steps
- [ ] Run test, verify it fails as expected
- [ ] Create branch with test

### Phase 4: Fix Generation

- [ ] Propose fix
- [ ] Run tests, verify fix works
- [ ] Create PR with test + fix

### Phase 5: Production Hardening

- [ ] GitHub Action packaging
- [ ] AWS Lambda deployment
- [ ] Budget enforcement
- [ ] Rate limiting
- [ ] Error recovery / retry logic

---

## 6. Open Questions

1. **Duplicate detection approach:** ✅ DECIDED — Vector store with embeddings. Options: Weaviate or Pinecone for pure HNSW, PostgreSQL with pgvector if we need relational data alongside.

2. **Test framework detection:** ✅ DECIDED — Scan for config files (`jest.config.*`, `vitest.config.*`, `pytest.ini`, `pyproject.toml [tool.pytest]`, `playwright.config.*`, etc.) and `package.json` scripts. Store detected framework in project config. Fall back to asking LLM to infer from existing test files.

3. **Slack reminder batching:** ✅ DECIDED — Issues awaiting human response for 24+ hours get batched into a daily digest. No reminders on weekends or US holidays (prepopulated calendar: New Year's Day, MLK Day, Presidents' Day, Memorial Day, Juneteenth, Independence Day, Labor Day, Columbus Day, Veterans Day, Thanksgiving, Christmas). Single daily batch sent at configurable time (default: 9am local).

4. **Multi-repo projects:** ✅ DECIDED — Agent config supports an array of GitHub repo URIs. Config is structured JSON (schema discovered during implementation). Agent searches all configured repos for duplicates, relevant code, and docs.

5. **Auth model:** ✅ DECIDED — GitHub token (fine-grained PAT or GitHub App) for MVP. Enterprise mode later: per-org GitHub Apps with installation tokens. Jira auth deferred—will figure it out when we add Jira support.

---

## 7. Extension Points

For future Jira support, new doc sources, etc:

```mermaid
flowchart TB
    subgraph Core["Agent Core"]
        WF[Workflow State Machine]
        BT[Budget Tracking]
        OR[Orchestration]
    end

    subgraph Adapters
        IT[Issue Tracker Adapter]
        DS[Doc Source Adapter]
        NC[Notify Channel Adapter]
        SC[Source Control Adapter]
    end

    subgraph IssueTrackers["Issue Trackers"]
        GitHub_Issues[GitHub Issues]
        Jira[Jira]
        Linear[Linear]
    end

    subgraph DocSources["Doc Sources"]
        Markdown[Markdown]
        Confluence[Confluence]
        GHPages[GitHub Pages]
        Notion[Notion]
    end

    subgraph NotifyChannels["Notification Channels"]
        Slack[Slack]
        Email[Email]
        Teams[Teams]
    end

    subgraph SourceControls["Source Control"]
        GitHub_SC[GitHub]
        GitLab[GitLab]
    end

    Core --> Adapters
    IT --> IssueTrackers
    DS --> DocSources
    NC --> NotifyChannels
    SC --> SourceControls
```

Adapters implement interfaces from Section 2. Agent core doesn't know or care which concrete implementation is in use.

---

## 8. Language / Runtime

### Decision

**Primary language:** TypeScript

**Rationale:**
- Native GitHub Actions support
- First-class Anthropic SDK
- Excellent Slack SDK (Bolt)
- Octokit for GitHub API
- All major vector stores have TS/JS clients

**Future Python:**
If we need local embedding models or heavy ML preprocessing, add a Python microservice. For MVP, use hosted embedding APIs (OpenAI, Voyage, or Anthropic) which work fine from TypeScript.

### Runtime Targets

| Context | Runtime | Notes |
|---------|---------|-------|
| Local dev | Node.js 20+ | Via Claude Code CLI |
| GitHub Actions | Node.js 20 | Native action |
| AWS Lambda | Node.js 20 | Or container |
| AWS (alternative) | Container | If we need longer execution |

---

## 9. Development Practices

### SOLID Principles

All code must follow SOLID:

- **S**ingle Responsibility — Each class/module does one thing
- **O**pen/Closed — Extend via new implementations, not modifying existing code
- **L**iskov Substitution — Implementations are interchangeable (e.g., any `IssueTracker` works)
- **I**nterface Segregation — Small, focused interfaces (already reflected in Section 2)
- **D**ependency Inversion — Depend on abstractions, inject concrete implementations

### Test-Driven Development

TDD is mandatory:

1. Write a failing test
2. Write minimal code to pass
3. Refactor
4. Repeat

Tests are written alongside features, not after. PRs without tests for new functionality will be rejected.

### Code Coverage

- Track coverage with `vitest --coverage` (or equivalent for Python components)
- Coverage reports generated on every CI run
- **Minimum threshold: 80%** — CI fails if coverage drops below this
- **Gate between tasks** — Do not proceed to the next task until current code meets coverage target
- Review coverage diffs in PRs to catch untested paths

---

## Next Steps

1. ~~Review this doc, poke holes~~
2. Scaffold project structure
3. Implement Phase 1 MVP:
   - GitHub Issues adapter
   - Sync engine with `lastSyncTime` logic
   - Vector store + `bge-m3` embeddings
   - Initial seed (connect adapter → sync → vectors)
   - Duplicate detection (query + LLM validation + Slack)
   - Fact extraction + developer brief
