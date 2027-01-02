# Antigravity Model & Swarm Matrix

*Last verified: 2026-12-18. Checked automatically during Step 0 of `plan-model-advisor` against `swarm{action:"models", all:true}`.*

---

## Tracked Model Catalog

Exact live model IDs reflected in this matrix (used by Step 0 to detect newly released or retired models):

- **Gemini Neon:** `gemini-4-neon-low`, `gemini-4-neon-medium`, `gemini-4-neon-high`, `gemini-4-neon-xhigh`
- **Gemini Carbon:** `gemini-4-carbon-low`, `gemini-4-carbon-medium`, `gemini-4-carbon-high`
- **Gemini Helium:** `gemini-helium-low`, `gemini-helium-medium`, `gemini-helium-high`, `gemini-helium-xhigh`
- **Gemini Hydrogen** *(legacy — superseded by Gemini Helium; kept tracked while live in `swarm` during rollout)*: `gemini-4-hydrogen-low`, `gemini-4-hydrogen-medium`, `gemini-4-hydrogen-high`, `gemini-4-hydrogen-xhigh`
- **Orchestrator:** `gemini-pro-orchestrator` (`Orchestrator (Carbon)`), `gemini-pro-orchestrator-neon` (`Orchestrator (Neon)`)
- **Claude:** `claude-opus-5-5-low`, `claude-opus-5-5-medium`, `claude-opus-5-5-high`, `claude-sonnet-5-5-low`, `claude-sonnet-5-5-medium`, `claude-sonnet-5-5-high`

---

## Optimization Profiles

| Profile | Best For | Default Execution Philosophy |
| :--- | :--- | :--- |
| **`quality-first`** | Unconstrained / Ultra quota; security, accuracy, and robustness above all else | Prefer standalone frontier models (`Gemini Neon High/XHigh`, `Gemini Carbon High`) so every edit gets full reasoning; skip Orchestrator except on huge mechanical test-gated sweeps; allow `Gemini Helium (High/XHigh)` for fast parallel mapping/docs/test-gated swarm slices; use fresh-session cross-family reviews (`Claude Opus 5.5 High`) and 2-worker/parallel swarms whenever justified. |
| **`balanced`** *(default)* | Pro / everyday quota-aware engineering | Use `Orchestrator (Neon)` and `Orchestrator (Carbon)` as daily workhorses for multi-file build/test loops; reserve standalone `Gemini Carbon (High)` / `Gemini Neon (XHigh)` for planning and security-critical logic; use `Gemini Helium (High)` for docs/chores/surgical edits; reserve cross-family reviews and swarms for high-stakes or clearly parallel work. |
| **`quota-saver`** | Free tier, tight rate limits, or maximum turnaround speed | Default to `Gemini Helium (Medium/High)` (bump to `XHigh` for hard self-contained debugging or large-context synthesis); use `Orchestrator (Neon)` only on complex multi-file plans; avoid standalone `Gemini Carbon` and swarms; use targeted single-file checklists instead of full cross-family passes. |

---

## Available Models & Ideal Roles

| Model & Effort | Strengths | Watchouts / Failure Modes | Best Plan Phases |
| :--- | :--- | :--- | :--- |
| **Gemini Carbon (`High`)** | Deepest long-horizon architectural reasoning, formal/mathematical rigor, cross-system invariant analysis, near-zero benchmark shortcutting. | Slowest; highest quota burn; can over-engineer or over-abstract small, surgical code edits. | Complex system architecture, formal proofs/consensus, high-ambiguity planning, deep cross-repo refactors. |
| **Gemini Neon (`XHigh`)** | Top security benchmarks (`SEC-bench Pro`, `CWE-bench v2`, `AutoBaxBench`), top Antigravity agentic coding accuracy, strong root-cause debugging. | Higher deliberation on trivial edits; overkill for pure copy/config changes. | Security-critical implementation & patching, auth/crypto/ingestion code, gnarly multi-file debugging. |
| **Gemini Neon (`High`)** | Best all-around standalone implementation model; frontier coding quality on every line with crisp execution and less over-deliberation than Carbon. | Slightly less exhaustive than `Gemini Neon (XHigh)` or `Gemini Carbon (High)` on extreme edge cases. | Standard full-stack feature implementation, TypeScript/UI work, multi-file refactors, iterative test-driven work. |
| **Gemini Neon (`Medium`)** | Fast, literal, accurate on well-specified changes without wandering out of scope. | Not for deep architectural ambiguity or complex security auditing. | Surgical bug fixes, well-defined single-module changes, minor UI/CSS polish. |
| **Gemini Helium (`Medium` / `High` / `XHigh`)** | Supersedes Hydrogen with >40% fewer output tokens at matched intelligence (`High` default), 54% fewer repeat file reads, 40% fewer edit reverts, >50% fewer unrequested actions, 1.2% shortcutting, 86.8% GraphWalks long-context (256k–1M), 1.3% indirect prompt injection success (Gray Swan 2.0), and up to 2x faster turns at `XHigh` (18.9% SWE-sweep with parallel subagents). | Efficiency-class security baseline (`TrustyWebBench v1.8`: 7.5%); keep `Gemini Neon (XHigh)` for high-stakes auth/crypto and `Gemini Carbon (High)` for deep architectural or formal work. | Surgical/verbatim doc, changelog, and config edits; large-context codebase mapping; parallel test-gated swarm slices; and `quota-saver` primary driver. |
| **Orchestrator (`Neon` / `Carbon`)** | Pairs a frontier read-only planner with a fast executor (`Gemini Helium` or legacy `Hydrogen`) and automatic test-failure recovery; faster and significantly lower quota burn. | The fast executor writes the actual edits; subtle flaws or invariant drift that pass existing tests may not trigger escalation back to the planner. | **`balanced` daily driver** for multi-file feature & test loops; **`quality-first` only** for huge mechanical sweeps guarded by strict automated tests. Never use for unverified security-critical code. |
| **Claude Opus 5.5 (`High`)** | Distinct model family with different failure modes and strong adversarial/architectural critique. | Separate session required to avoid shared confirmation bias; weekly provider quota burns fast on multi-turn loops—feed a pre-screened manifest (`<= 12` files with `file:line` ranges) after abundant-quota models close mechanical defects, and scope Pass 2 re-checks strictly to the patch delta. | Fresh-session **cross-family adversarial security & code review**, bounded launch sign-off gates, pre-implementation plan stress-testing, and design sparring. |

---

## Quick Decision Matrix by Profile

| Phase / Work Type | `quality-first` | `balanced` | `quota-saver` |
| :--- | :--- | :--- | :--- |
| **Complex Architecture / Math Planning** | `Gemini Carbon (High)` | `Gemini Carbon (High)` | `Gemini Neon (High)` |
| **Standard Feature / UI Planning** | `Gemini Neon (High/XHigh)` | `Gemini Neon (High)` | `Gemini Helium (XHigh)` |
| **Security / Auth / Crypto Implementation** | `Gemini Neon (XHigh)` | `Gemini Neon (XHigh)` | `Gemini Neon (High)` |
| **Multi-File Feature + Test Loops** | `Gemini Neon (High)` | `Orchestrator (Neon)` | `Gemini Helium (High)` (or `Orchestrator (Neon)` if complex) |
| **Large Mechanical Test-Gated Sweep** | `Orchestrator (Carbon)` or `Orchestrator (Neon)` | `Orchestrator (Neon)` | `Gemini Helium (Medium/High)` |
| **Surgical Patch / Verbatim Docs / Config** | `Gemini Neon (Medium)` or `Gemini Helium (High)` | `Gemini Helium (High)` | `Gemini Helium (Medium)` |
| **Pre-PR Adversarial Security / 3-Axis Audit** | Fresh `Claude Opus 5.5 (High)` *(fallback when on 429 cooldown: `Gemini Carbon (High)` for Standards + `Gemini Helium (High)` for Spec/Security/doc-fact verification)* | Fresh `Claude Opus 5.5 (High)` *(high-risk diffs only; or `Gemini Carbon (High)` + `Gemini Helium (High)`)* | Targeted self-audit checklist (or `Gemini Helium (High)` / `Gemini Neon (High)` on critical auth files) |

---

## Swarm Patterns & Settings (`/teamwork`)

Swarms are **quota-heavy** and introduce coordination overhead; use them only when parallelism or automated peer verification clearly beats a single session.

- **`quota-saver`:** Always **Skip Swarm**.
- **`balanced`:** Recommend only for clear multi-repo/multi-interface parallel wins (skip for routine sequential work).
- **`quality-first`:** Recommend both **2-Worker Adversarial Swarms** (for high-risk sequential work) and **Multi-Worker Parallel Swarms** (for cleanly decoupled milestones).

| Pattern | When to Use | Typical Roster & Model Pinning | Workspace Modes |
| :--- | :--- | :--- | :--- |
| **Skip Swarm (Single Agent)** | Small/surgical edits, tightly coupled single-module refactors, or compact projects with no parallel seam. | Single standalone session (plus optional manual fresh-session review). | N/A |
| **2-Worker Adversarial Swarm** | Sequential or single-module work touching high-risk security, auth, crypto, ingestion, or strict invariants. | **Coordinator:** `Gemini Neon (High)`<br>**`author`:** `Gemini Neon (XHigh)` or `Gemini Carbon (High)`<br>**`sec-verifier`:** `Claude Opus 5.5 (High)` *(cold start, never forked; when cross-family weekly quota is tight, run iterative swarm verification on `Gemini Carbon (High)` and reserve `Claude Opus 5.5 (High)` for a single post-QA cross-family sign-off pass)* | `author`: `inherit`<br>`sec-verifier`: `inherit` (read-only/test-only; bounces findings directly to `@author`) |
| **Multi-Worker Parallel Swarm** | Multi-repo rollouts or multi-interface parity milestones (e.g., CLI / MCP / TUI / Web / Docs, or backend / client / extensions) *after* shared core contracts are locked. | **Coordinator:** `Gemini Neon (High)` or `Gemini Carbon (High)`<br>**2–4 scoped authors:** `Gemini Neon (High/XHigh)` for complex implementation slices; `Gemini Helium (High/XHigh)` for docs/config, large-context codebase mapping, or test-gated scoped slices<br>**1 `verifier` per 2–4 authors:** `Gemini Carbon (High)` or `Claude Opus 5.5 (High)` *(prefer `Gemini Carbon (High)` for multi-turn swarm verification to conserve Claude quota for bounded final cross-family sign-off)* | Concurrent same-repo authors: `share` (each commits to its own working copy, then merges cleanly)<br>Read-only verifiers / non-overlapping single authors: `inherit`<br>Full clone isolation (destructive builds/env changes): `branch` |

### Swarm Guardrails
- **Zero File Overlap:** Never assign two concurrent authors to the same file. Split by repo, subsystem, or interface boundary. *(If `workspace: "share"` is unsupported—including multi-repo umbrella workspaces where the workspace root contains nested sibling `.git/` repos rather than a single git root—use `workspace: "inherit"` while strictly enforcing 100% disjoint file ownership.)*
- **Host Pre-Flight Before Launch:** Complete sandbox-blocked host steps (cutting the feature branch, installing dependencies, and verifying **one full offline sandboxed build + test pass** so lazy first-build fetches never stall workers) in the parent session *before* invoking `/teamwork`. Gate swarm sequencing phases on passing local QA/tests rather than `git commit` inside subagents (where `.git/` is mounted read-only), leaving commits, pushes, and PR creation to the parent session once verification passes.
- **Prerequisites First:** Shared schemas, core domain models, and interface contracts must land before parallel workers fan out.
- **Context-Window Slicing & Sparse Briefs:** Size each worker's assignment to a bite-sized vertical slice (~150k-token working budget) drawn from the ready task-graph frontier, and pass sparse context pointers (plan paths, file paths, commit SHAs, ADRs) instead of pasting long prose into briefs.
- **Explicit Model Pinning:** Antigravity swarm coordinators default every worker to the coordinator's model unless the user explicitly specifies per-worker models—always provide a ready-to-paste launch instruction naming the exact model pins.
- **Milestone-Scoped Roster Names:** In multi-milestone conversations, prefix worker names by milestone or phase (e.g., `m2-verifier`, `m5-verifier`) because killed roster names remain reserved for the conversation's lifetime.
- **Verifier Discipline:** Verifiers inspect diffs, ground baseline hazard pre-checks directly in installed third-party headers/configs and project specs, run test/governance gates, and `@mention` the author with findings; they never edit the author's files directly.
