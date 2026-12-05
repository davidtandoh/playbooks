---
status: published
published: 2026-12-05
claim_review: complete
privacy_review: complete
category: AI-assisted engineering & software factories
topics:
  - architecture
  - verification
  - delivery-gates
applies_when:
  - designing a new system, schema, CLI, or operator UI before writing code
  - choosing domain models, wire formats, or interaction patterns across languages
  - replacing ad-hoc config lists or custom glue with generic, config-driven mechanisms
signals:
  - reference architecture
  - backstage catalog
  - generic design
  - avoid reinventing the wheel
  - industry pattern
  - per-language reference
path_globs:
  - "**/catalog-info.yaml"
  - "**/schema/**"
  - "**/docs/architecture*"
key_rules:
  - Name the established reference pattern or codebase before writing a bespoke schema or workflow. (#rule-of-thumb)
  - Build generic, config- and schema-driven mechanisms; never hardcode host names, repo names, or paths in core logic. (#rule-of-thumb)
  - Adopt standard wire formats and descriptors (Backstage catalog-info.yaml, OpenTelemetry OTLP, JSON Schema) while keeping the implementation small. (#cross-cutting-domain-models)
  - Pick 1-2 reference repositories from the target language stack and follow their boundary and testing idioms. (#per-language-reference-registry)
---

# Reference Architectures & Per-Language Patterns

> **Primary sources:** [Backstage System Model](https://backstage.io/docs/features/software-catalog/system-model), [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/), [ripgrep](https://github.com/BurntSushi/ripgrep), [Jujutsu (jj)](https://github.com/jj-vcs/jj), [uv / ruff (Astral)](https://github.com/astral-sh/uv), [Tailscale](https://github.com/tailscale/tailscale), [Radix Primitives](https://www.radix-ui.com/primitives), [Flutter Architecture Guide](https://docs.flutter.dev/app-architecture), [Linear Design Principles](https://linear.app/method).

A curated registry of well-architected reference projects and standard domain models to borrow from **before** inventing bespoke schemas, abstractions, or UX patterns.

## Rule of Thumb

1. **Name the reference before coding.** State which established pattern or reference codebase you are adopting and any intentional divergence.
2. **Build in generics, never hardcode.** Parameterise host names, repo names, paths, and policies through declared schemas or discovery conventions.
3. **Simplify the implementation, not the model.** A small static binary can speak standard Backstage `catalog-info.yaml` and OpenTelemetry OTLP without heavyweight runtimes.

## Per-Language Reference Registry

| Stack | Reference Projects | Architecture & Code Patterns to Borrow |
| --- | --- | --- |
| **Rust (CLI, daemons, tooling)** | [`ripgrep`](https://github.com/BurntSushi/ripgrep), [`jj`](https://github.com/jj-vcs/jj), [`zellij`](https://github.com/zellij-org/zellij), [`ratatui`](https://github.com/ratatui/ratatui) | Flat crate first; pure core logic separated from OS/TTY I/O; zero `unwrap`/`expect`/`panic` in prod; deterministic offline tests; bounded memory & fast cold start. |
| **TypeScript / Web UI** | [Linear](https://linear.app/method), [Raycast](https://www.raycast.com/), [Backstage](https://backstage.io/), [Radix Primitives](https://www.radix-ui.com/primitives) | Keyboard-first navigation (`⌘K`, single-key views); flat hairline data tables (`0px` row radius, `tabular-nums`); calm split-pane inspectors; accessible unstyled primitives; progressive disclosure. |
| **Python (Tooling & Data)** | [`uv`](https://github.com/astral-sh/uv), [`ruff`](https://github.com/astral-sh/ruff), [`pydantic`](https://github.com/pydantic/pydantic), [`dbt-core`](https://github.com/dbt-labs/dbt-core) | Explicit typed schemas at boundaries; deterministic lockfiles; pure transformation modules separate from I/O; stdlib-only for lightweight operational hooks. |
| **Flutter / Dart** | [Flutter Compass App](https://docs.flutter.dev/app-architecture), [`flutter/packages`](https://github.com/flutter/packages), [`shorebird`](https://github.com/shorebirdtech/shorebird) | Strict UI / ViewModel / Repository / Service layering; immutable state models; command pattern for async actions; widget & golden tests proving observable behaviour. |
| **Kotlin / Android / Backend** | [Now in Android](https://github.com/android/nowinandroid), [Ktor](https://ktor.io/), [Konsist](https://github.com/LemonAppDev/konsist) | Unidirectional data flow (`StateFlow`); modular feature boundaries enforced by architecture tests (`Konsist`); offline-first repository sync. |
| **Go / Infra / Networking** | [`tailscale`](https://github.com/tailscale/tailscale), [`caddy`](https://github.com/caddyserver/caddy), [`prometheus`](https://github.com/prometheus/prometheus) | Explicit context timeouts on every I/O boundary; single static binary with declarative desired-state config; self-healing control loops; structured `/healthz` & metrics. |

## Cross-Cutting Domain Models

| Domain | Standard Pattern to Adopt | What It Replaces |
| --- | --- | --- |
| **Software & Fleet Catalog** | Backstage `catalog-info.yaml` (`kind: System \| Component \| Resource`, `spec.owner`, `spec.system`, `spec.lifecycle`, `spec.dependsOn`) | Hardcoded repo lists and unlinked workspace folders |
| **Agent & Tool Telemetry** | OpenTelemetry OTLP + GenAI semantic conventions (`gen_ai.operation.name`, `gen_ai.tool.name`, `gen_ai.request.model`) | Ad-hoc log scraping and mismatched per-harness schemas |
| **Reliability & Release Gates** | Google SRE SLIs/SLOs + burn-rate error budgets + priority preemption (`P0` interactive vs `P2/P3` batch) | Best-effort manual monitoring and runaway background loops |
| **Desired-State Operations** | Plan -> Confirm -> Apply -> Receipt (Terraform / GitOps pattern) | Imperative scripts with silent side effects |

## Pre-Design Checklist

- [ ] Identified 1–2 reference implementations from the registry for this stack/domain.
- [ ] Confirmed whether an established descriptor/wire format (`catalog-info.yaml`, OTLP, JSON Schema) fits before inventing a new format.
- [ ] Verified zero hardcoded hosts, repos, accounts, or paths in core logic.
- [ ] Documented any intentional divergence in an ADR or PR summary.
