# Personal AI Ecosystem

**A local-first personal assistant built around explicit approval, evidence freshness, and recoverable execution.**

> Public engineering case study. The production repository, operational data, credentials, private evaluation records, and implementation source remain private.

## Why I built it

Most assistants are good at producing text and weak at acting safely on personal systems. PAIE explores a stricter model: the assistant may retrieve context, prepare a proposal, and explain what it intends to do, but the owner controls every external effect.

The system combines personal knowledge, conversations, tasks, planning, Gmail and Calendar integrations, and local model execution. Its engineering focus is the boundary between a useful recommendation and an authorized action.

## System shape

```mermaid
flowchart LR
    UI[Owner-facing web app] --> CE[Context Engine]
    CE --> MEM[(Structured memory)]
    CE --> EXT[(Gmail and Calendar snapshots)]
    CE --> AI[AI Core]
    AI --> PROP[Reviewable proposal]
    PROP --> GATE{Approval Gate}
    GATE -->|rejected or expired| STOP[No effect]
    GATE -->|exact approval| POL[Policy Engine]
    POL --> REG[Tool Registry]
    REG --> EXEC[Bounded executor]
    EXEC --> VERIFY[Receipt verification]
    VERIFY --> AUDIT[(Audit log)]
```

The model is advisory. Server-owned contracts select sources, validate structured output, and decide which tools are eligible. Provider calls do not run inside model code.

## Approval Gate and Zero-Send Guarantee

Email and Calendar actions are prepared as previews. A preview binds the proposed recipient, content, source evidence, account, and operation identity. The owner must approve that exact preview before execution.

The send path fails closed when approval is missing, expired, changed, or ambiguous. Draft approval does not imply send approval. A successful model response does not imply permission to contact a provider. The system records an external effect only after it verifies the provider receipt.

```mermaid
sequenceDiagram
    participant O as Owner
    participant A as PAIE
    participant P as Provider
    O->>A: Request an action
    A-->>O: Exact preview and evidence
    O->>A: Approve bound preview
    A->>A: Revalidate policy, identity, version, TTL
    alt validation passes
        A->>P: Execute once
        P-->>A: Provider receipt
        A-->>O: Verified result
    else validation fails
        A-->>O: Refusal or fresh preview required
    end
```

## Freshness and content integrity

PAIE treats stored context as versioned evidence. Selected records carry stable identities, hashes, timestamps, and lifecycle state. Before a proposal is shown or executed, the server re-reads the canonical source and checks that the referenced version still matches.

Time-limited previews expire after a bounded window. Stale Gmail or Calendar coverage is labeled instead of presented as current. A record date is never substituted for a successful synchronization time. Changed, archived, missing, or ambiguous sources force a new review.

## TOCTOU protection

Approval and execution are separate moments, so the system defends against time-of-check/time-of-use changes:

- previews bind the source version and proposed payload;
- execution revalidates the target under transactional locking;
- stale plan resources and receipts are rejected;
- browser-bound confirmation and single-use operation identities prevent a captured preview from becoming a reusable capability;
- ownership fences prevent a late worker from overwriting a newer operation.

## Idempotency, concurrency, and recovery

Durable operation identities and unique deduplication keys make identical retries observable and safe. PostgreSQL transactions, optimistic revisions, row locks, and session-level advisory locks serialize sensitive paths. Execution journals distinguish prepared, committed, verified, interrupted, blocked, and recovery-required states.

A process restart does not silently replay a provider action. Recovery verifies the operation identity, current owner, receipts, resource state, and committed phase. Unknown or conflicting state is quarantined for operator review.

## Auditability

The audit model separates four facts that are often collapsed in assistant products:

1. what the owner asked for;
2. what PAIE proposed;
3. what the owner approved;
4. what the provider verifiably did.

Historical failures are preserved. A later cleanup attestation can document the current resource state, but it does not rewrite an earlier uncertain result as successful.

## Tool Registry and integrations

Tools declare their capability, input and output contracts, permission requirements, and whether human approval is mandatory. The controller validates dependency order, budgets, cancellation, and partial failure before it schedules a tool.

Implemented integrations include bounded Gmail and Google Calendar acquisition, draft preparation, separately approved provider actions, local task creation, structured planning, and local notifications. Provider health and OAuth scope availability are checked independently from configuration records.

## Structured memory and context

PAIE stores conversations, observations, tasks, projects, goals, plans, external-event snapshots, and source relationships in PostgreSQL through Prisma. Retrieval is bounded and source-scoped. Superseded or historical memories are excluded by default, while explicit historical queries remain possible.

Restricted identity data uses a separate AES-256-GCM encrypted file with authenticated revisions, random nonces, exclusive writes, atomic replacement, and private recovery controls. It is excluded from normal memory retrieval, model prompts, search, and provider requests.

## Technology

- Next.js and TypeScript
- PostgreSQL and Prisma
- Zod contracts for boundary validation
- Local model execution through coordinated Ollama and experimental MLX paths
- Google OAuth integrations for Gmail and Calendar
- Transactional workers with durable recovery checkpoints
- Browser, HTTP, integration, and deterministic acceptance harnesses

## Testing approach

The project uses focused unit and contract suites, disposable PostgreSQL integration tests, isolated browser checks, offline production builds, provider-failure simulations, restart and replay tests, and deployment verification. Release checks cover Host and Origin enforcement, database preservation, credential preservation, artifact manifests, rollback checkpoints, and worker state.

The current 7 December 2026 release reports passing focused PostgreSQL suites, TypeScript, lint, an offline build, 369 independently verified artifacts, and HTTP security checks. Release activation did not run inference or provider operations.

## Verified today

- Exact project and goal selection precedes bounded fuzzy matching.
- Typed follow-up choices persist across conversation turns.
- Changed or archived sources are revalidated before use.
- Approval, policy, execution, receipt verification, and audit records are separate stages.
- Sensitive execution paths use durable identities, locks, fences, and recovery checkpoints.
- Gmail and Calendar data can be acquired into bounded local snapshots.
- The production worker is stopped and the scheduler is disabled unless deliberately activated.

## Experimental or incomplete

- Qwen3.5 4B is installed and hash-verified, but has no accepted production role.
- MLX integration remains isolated and has unresolved cleanup evidence from one private test.
- Generative planning and personal answer quality are not accepted as production-ready.
- Sustained foreground and unattended background operation remain open.
- The broader M2.4 milestone is open; M2.5 has not started.
- The interface needs a dedicated product-design pass.

## Disclosure boundary

This repository contains documentation and synthetic diagrams only. It intentionally excludes source code, schemas, migrations, prompts, private test fixtures, personal records, logs, screenshots with real data, local paths, credentials, provider identifiers, operational fingerprints, and deployment details.

