---
title: Agent memory and continuous learning
summary: How to build cross-session agent memory and post-session learning loops over immutable event logs using an L0 hot cache, L1 high-scent index, and L2 verbatim log instead of lossy vector/graph or dreaming stores.
audience:
  - platform-engineering-lead
buyer_question: Should we invest in specialized vector/graph memory stores and dreaming wikis, or build closed-loop search over immutable event logs?
category: Agent systems
topics:
  - memory
  - architecture
  - retrieval
  - evals
  - cost
  - observability
status: draft
created: 2026-12-03
published: null
updated: 2026-12-03
claim_review: pending
privacy_review: pending
applies_when:
  - designing cross-session memory for coding or operational agents
  - deciding between vector/graph memory stores, compiled wikis, and searchable event logs
  - building a post-session reflection or continuous-learning loop that updates rules or skills
signals:
  - agent memory
  - event log
  - dreaming
  - memory consolidation
  - continuous learning
  - fts5
  - bm25
  - session history
key_rules:
  - Defer compression until query time; keep an immutable, searchable verbatim event log as the lossless source of truth. (#1-the-bitter-lesson-applied-to-agent-memory)
  - Structure memory as a three-tier cache over the event log: L0 hot cache with event citations, L1 high-scent index, and L2 lossless event log. (#2-the-3-tier-bitter-lesson-memory-architecture)
  - Expose minimal, read-only, bounded search tools over the log rather than a complex entity-graph write API. (#3-minimal-closed-loop-retrieval-tool-surface)
  - Focus post-session learning loops on L0 invalidation and L1 information scent, not lossy dreaming prose that replaces verbatim logs. (#4-designing-continuous-learning-without-the-dreaming-trap)
  - Separate operational telemetry traces from verbatim recall logs. (#5-decision-gate-and-production-checklist)
---

# Playbook: Agent Memory and Continuous Learning

A practical, opinionated guide for designing cross-session memory and post-session learning loops that improve as models get stronger instead of turning into stale, expensive scaffolding.

## Sources

- Arjun Kumar / Hatchery — [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) (2026-12-02)
- Alan Zhang, Abhishek Govindarasu, Andrew Li / Judgment Labs — [TrajectoryStore: Agent data has a new form](https://www.judgmentlabs.ai/blogs/trajectorystore) (2026-12-02)
- Dosu — [Seshi (open-source coding-agent session capture, redaction, and search)](https://github.com/dosu-ai/seshi) (MIT)
- Arize AI (`@tofuadmiral`) — [Traces are the new oil (post-training small models from production traces)](https://x.com/tofuadmiral/status/2128173899632316789) (2026)
- Richard Sutton — [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) (2019)
- Companion playbooks: [Building AI Agents](../building-ai-agents.md) (within-session context editing and compaction) and [Building Reliable Agents](../building-reliable-agents.md) (observability, token economics, and memory hygiene)

**Confidence tags used inline:** `[verified]` = directly backed by a cited primary source above; `[practice]` = standard engineering synthesis or operational pattern.

> **Governing principle:** *defer compression until query time.* Keep an immutable, searchable verbatim event log as the source of truth, and treat every summary, index, rule file, or wiki page as a disposable, cited cache over that log.

## 0. The four-line summary

1. **Raw event logs + closed-loop search** (SQL / FTS5 / BM25) beat specialized vector/graph memory stores on both accuracy and cost, and scale up as models get smarter `[verified]`.
2. **Pre-digested "dreaming" wikis help smaller/mid-tier models, not frontier models** — early compression discards task-relevant detail before future queries are known `[verified]`.
3. **Structure memory like a CPU cache hierarchy:** **L0** hot cache (zero-hop cited facts/rules with invalidation), **L1** high-scent index (one-hop pointers into sessions), and **L2** lossless append-only event log `[verified]`.
4. **Separate recall from telemetry and deduplicate trajectories:** verbatim, content-addressed session logs power agent recall and long-term storage; OTLP trace stores measure operational SLIs (latency, errors, retries, cost) `[practice]`.

## 1. The Bitter Lesson applied to agent memory

Every memory system performs three operations: **encoding** (experience to store), **consolidation** (store to better store), and **retrieval** (store to context) `[verified]`. Each operation can be **open-loop** (fixed heuristics run blindly on every turn) or **closed-loop** (the agent observes results and refines its query) `[verified]`.

### Why specialized open-loop memory systems underperform

| Approach | Store | Encoding / Consolidation | Retrieval | Failure mode |
| --- | --- | --- | --- | --- |
| **Compaction** | Rolling summary | Open-loop (context-limit summary) | Prepend summary | Silently drops specifics needed 20 sessions later `[verified]` |
| **Atomic fact / vector stores (e.g. Mem0)** | Fact embeddings | Open-loop per-turn extraction | Top-k vector lookup | High ingest/extraction cost; premature lossy encoding `[verified]` |
| **Temporal graphs (e.g. Supermemory)** | Extracted entities + graph | Open-loop batched extraction + dreaming | Profile + hybrid search | Hand-crafted schema becomes a ceiling on frontier models `[verified]` |
| **Sleep-time wiki ("dreaming")** | Compiled Markdown wiki | Open-loop post-task reflection | Search + pinned index | Helps weaker models; adds no net gain over raw logs on frontier models `[verified]` |
| **Raw event log + agentic search** | Immutable append-only log | **None (verbatim append)** | **Closed-loop SQL + FTS5 / BM25** | Needs good information scent so agents do not abandon search early `[verified]` |

### Empirical anchor (Hatchery, Dec 2026)

| Benchmark | Key result `[verified]` | Design takeaway |
| --- | --- | --- |
| **DolphinBench (600 tasks, GPT-5.6 Luna)** | Raw logs: **85.7% at $4.73** vs Graphon V1 (84.0% at $11.84), Mem0 (70.7% at $96.21), Supermemory (59.2% at $345.64) | Closed-loop search over raw logs sets the cost/accuracy Pareto frontier (~20x cheaper than Mem0 at +15 pts higher accuracy). |
| **Intelligence scaling (DolphinBench & BEAM)** | GPT-6 Luna to GPT-6.1 Sol lifts raw-log accuracy **+6.6 pts** on DolphinBench (87.2% to 93.8%), **+6.4 pts** on BEAM-100K, **+9.9 pts** on BEAM-1M, and **+13.8 pts** on BEAM-10M (53.2% to 67.0%) at ~8–10x lower cost than bare 500K ICL | Stronger models write sharper queries; the advantage grows as history gets longer. |
| **Continual Learning Bench (40 stateful SQL episodes, mid-run schema migration)** | Raw logs nearly double stateless baseline (`0.422` to `0.768` Opus 5.5; `0.282` to `0.727` GPT-6.1 Terra). Adding a dreaming wiki helps smaller/mid models (**+0.227** Sonnet 5.5, **+0.134** Haiku 5.5, **+0.118** GPT-6 Luna), narrows on GPT-6.1 Sol (**+0.039**), and vanishes on top frontier models (**-0.004** GPT-6.1 Terra, **-0.011** Opus 5.5) | Treat compiled wikis and instruction rules as **scaffolds for smaller models and invariants**, not substitutes for raw logs. |

## 2. The 3-tier Bitter-Lesson memory architecture

Model agent memory like a computer's cache hierarchy over an immutable event log `[verified]`:

```mermaid
flowchart TB
    L0["L0 · Hot Cache (0 hops) - Pinned rules, preferences, invariants with event refs and invalidation"]
    L1["L1 · High-Scent Index (1 hop) - FTS5/BM25 snippets, session summaries, KB pointers into log ranges"]
    L2["L2 · Immutable Event Log (unlimited) - Verbatim session transcripts queried via list, search, read, query"]
    L0 -->|"derived from and invalidated by"| L1
    L1 -->|"points into"| L2
```

| Tier | Hops | Purpose | Concrete artifacts `[practice]` | Sizing & decay rule |
| --- | --- | --- | --- | --- |
| **L0 — Hot Cache** | 0 | Avoid re-searching stable, high-frequency facts and hard constraints every turn | Pinned instruction files (`AGENTS.md` / `CLAUDE.md`), active skills, stable env facts | Keep strictly small; **every entry cites its source event/session** and is invalidated on contradiction `[verified]` |
| **L1 — Index** | 1 | Provide high *information scent* so searchers find the right log slice in 1–2 hops instead of giving up | FTS5/BM25 index, dated episode summaries, curated KB pages linking to session IDs | Optimize for scent (exact identifiers, error strings, date ranges, links back to L2) `[verified]` |
| **L2 — Event Log** | 2+ | Lossless source of truth; defer compression until the actual query arrives | Append-only redacted session transcripts (JSONL / SQLite) archived to cheap disk | Never expire silently while keeping only lossy summaries; redact secrets at ingress `[practice]` |

### Why standard OTel spans bloat L2 storage (TrajectoryStore, Dec 2026) `[verified]`

Standard OpenTelemetry tracing stores each LLM call's full accumulated chat history as a span attribute (`gen_ai.input.messages`). Because long-horizon coding agents resend prior turns on every call, **~98% of stored message bytes are quadratic duplicates** `[verified]`.

| Storage model (79,360 coding-agent LLM calls / 1 week) | 1-week size | 1-month size | Search data read / SQL time | Exact per-call context after compaction/edits? |
| --- | --- | --- | --- | --- |
| **Standard OTel spans** | 92 GB | 265 GB | 406 GB / 806 s | Yes |
| **Delta-only ("new messages only") OTel** | 2.3 GB | 7.2 GB | 70 GB / 127 s | **No** (breaks when history is compacted or edited) |
| **Content-addressed items + per-call hash list (TrajectoryStore)** | **1.5 GB (~60× smaller)** | **4.5 GB** | **41 GB / 81 s (~10× faster)** | **Yes** |

Hash every distinct message, tool call, and tool result once, and record each call as an ordered list of item hashes `[verified]`. For coding-agent teams specifically, open-source session toolkits (such as MIT-licensed [Seshi](https://github.com/dosu-ai/seshi)) illustrate the complementary boundary: **observability tools trace the agents you build; session stores capture, redact, index, and retain the sessions of the coding agents you build with** in an open storage layout exposed over MCP `[verified]`.

## 3. Minimal closed-loop retrieval tool surface

Do not expose a bloated entity-graph API. Four read-only primitives are enough for multi-session recall `[verified]`:

| Tool | Role | Design guardrail `[practice]` |
| --- | --- | --- |
| `sessions_list` | List sessions with IDs, timestamps, repo/scope, and turn counts (date-filterable) | Paginate/bound rows; return high-scent titles or first-turn summaries |
| `sessions_search` | Full-text search (SQLite FTS5 or BM25) returning ranked snippets with `session_id` + `seq` | Return surrounding snippet + exact sequence bounds so the next call is 1 hop |
| `sessions_read` | Read a verbatim turn window (`from_seq..to_seq`) from one session | Hard byte/token cap per call so one read never blows the active context window |
| `sessions_query` | Optional read-only SQL over metadata tables (`sessions`, `turns`) | Strictly read-only (`SQLITE_OPEN_READONLY` / query timeout / row cap) |

For single-session long-horizon recall, the same pattern reduces to three read-only tools: `describe` (schema + samples), `search` (FTS5 snippets), and `query` (read-only SQL) `[verified]`.

## 4. Designing continuous learning without the dreaming trap

Post-session learning loops (reflection, curation, or sleep-time consolidation) fail when they try to pre-digest every past session into sprawling prose `[practice]`. Align the loop with the 3-tier cache model instead:

### What a good post-session learning loop does `[practice]`

1. **Prunes and invalidates L0:** Detects contradictions between recent session events and pinned rules/skills, proposing deletions or updates with exact event citations.
2. **Promotes only high-frequency or high-severity invariants to L0:** Promotes a rule only when the same friction recurs across sessions or guards an irreversible failure mode — especially valuable when smaller/faster subagents run routine tasks.
3. **Maintains L1 information scent:** Writes terse, structured episode pointers (what broke, repo, commit, exact error signature, `session_id`) linked back to verbatim L2 logs.
4. **Keeps proposals human-gated:** Emits diffable, reviewable proposals rather than letting an unsupervised loop mutate system prompts or rules silently.

### What it does not do `[practice]`

- Never deletes or short-expires raw L2 session logs on the assumption that compiled summaries captured everything.
- Never dumps unverified conversation chatter into L0 without source citations or a review/invalidation path.
- Never uses OpenTelemetry infrastructure spans as the primary recall store (raw traces are mostly transport/framework noise and quadratic chat-history copies; keep traces for SLIs — latency, error rates, retries, cost — and deduplicated verbatim session logs for recall).

### Refining production traces into owned small models (Arize Alyx case study, 2026) `[verified]`

Clean, verbatim traces are not only for recall and debugging — they already contain almost an entire post-training pipeline (full inputs, tool definitions, final outputs, costs, and holdout evals) `[verified]`.

- **Pick one narrow, high-volume step** (classification, extraction, query generation, routing) rather than the whole agent `[verified]`.
- **Measure the loop before blaming the model:** In Arize's 598-turn holdout, single-shot Sonnet 5 (**85.7%**, `1.7s`) beat multi-step tool-loop Sonnet 5 (**63.9%**, `6.6s`) by **>20 percentage points** and **4× speed** (human-labeled 100-turn subset: `77%` vs `50%`) because multi-step loops add handoff, retry, and give-up failure modes `[verified]`.
- **Split by session, calibrate the grader, and favor SFT over RL first:** Holding out 15% of *sessions* (never turns, preventing leakage) and calibrating the production judge against 100 blind human labels (88–90% agreement), ~1,800 SFT examples (<$100 total spend) brought `Qwen3.5-9B` to **83.9%** (`0.9s`, `$0.002`/turn — ~15× cheaper than Sonnet 5) and `Qwen3.6-35B` to **86.2%** (`1.6s`, `<$0.001`/turn; human-labeled `84%`, ~25 min / ~$31 LoRA run). Adding GRPO nudged human scores `+3 pts` and judged scores `-0.5 pts` — SFT + a calibrated grader did almost all the work `[verified]`.
- **Plan-before-spend workflow discipline:** Keep resumable step manifests (`post-train.json`), compute offline `plan` estimates (rows, tokens, estimated dollars with zero network calls), and require explicit `--confirm` before any spend (training or temporary eval deployment with automatic teardown) `[verified]`.

## 5. Decision gate and production checklist

### Which memory tier to invest in first?

| Situation | Build this first | Skip for now |
| --- | --- | --- |
| **Frontier models + growing multi-session history** | Lossless redacted, content-addressed **L2** session archive + closed-loop **L1** FTS5/BM25 search tools (`sessions_list/search/read`) `[verified]` | Custom vector DBs, entity graphs, automatic per-turn fact extractors |
| **Fast/smaller models repeating the same repo mistakes** | Tight **L0** pinned rules/skills + post-session **L0** review/invalidation loop `[verified]` | Unbounded prompt stuffing |
| **Agents abandoning search too early on large logs** | Improve **L1** information scent (better episode titles, error-code snippets, date/repo filters) `[verified]` | Turning logs into lossy summaries that sever verbatim links |
| **Need cost/reliability visibility across a fleet** | Central OTLP trace store with redaction at source + retention caps `[practice]` | Mixing operational spans into agent recall prompts |

### Production checklist `[practice]`

- [ ] **L2 retention protected:** Redacted verbatim session logs are archived durably in an open, content-addressed layout (not auto-purged on 7-day rolling windows).
- [ ] **Redaction before storage:** Secrets, tokens, and credentials are stripped before logs or traces leave the source host.
- [ ] **Read-only, bounded search tools:** `sessions_list`, `sessions_search`, and `sessions_read` enforce strict byte/row limits and read-only access.
- [ ] **L0 entries carry citations & expiry:** Every pinned fact, rule, or skill references its source event/PR and can be invalidated when contradicted.
- [ ] **Proposal-first learning loop:** Post-session learning proposes L0 edits and L1 index updates for review instead of mutating live instructions silently.
- [ ] **Operational traces separated from recall:** OTLP spans feed SLIs, drop/error alerts, and capacity budgets, keeping recall search fast and clean.
