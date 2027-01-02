---
name: pr-brief
description: >-
  Write a visual-first pull request description and Mk1 Eyeball review
  walkthrough: smallest clear visual (pseudocode, call tree, component tree,
  file tree, Mermaid, or diff), concrete Before/After Evidence, and Merge
  Danger (One-Way vs. Two-Way Door plus Blast Radius). Works with gh CLI when
  authenticated or outputs copy-ready Markdown without gh. Use when drafting,
  updating, or reviewing a PR description or walkthrough.
---

# PR Brief

Drafts concise, visual-first pull request descriptions built for fast human (**Mk1 Eyeball**) review.

Skip all preambles and keep prose brief. Match the repository's domain vocabulary from `GLOSSARY.md` (if present; skip quietly if absent).

> **Project overlay (optional):** If `.agents/overrides/pr-brief.md` exists in the workspace or repository root, read it first and apply its `Overrides`, `Extensions`, and `Disabled / Not Applicable` deltas on top of this skill.

---

## 1. Graceful Preflight

Before drafting, ground the brief in the actual diff and runtime evidence:

1. **Inspect the diff:** Run `git diff <base>...HEAD --stat` and `git log <base>..HEAD --oneline` (default `<base>` to `main` or the user-specified target branch/commit). Read changed hunks as needed so every diagram, symbol, and file path is accurate.
2. **Gather real evidence:** Check recent test/validator output, screenshots, or live probe results from this session. Never fabricate or extrapolate evidence—if Before/After proof is missing, run the check (if safe and local) or mark the gap explicitly for the user to supply.
3. **Redact secrets first:** Replace tokens, cookies, API keys, passwords, or private credentials in any pasted output with `<REDACTED>`.
4. **Choose delivery mode cleanly:**
   - **Milestone completion / Mk1 Eyeball review handoff (default after implementation):** The pull request *is* the human review surface alongside `walkthrough.md`. Write or append `# Milestone M+1` to the session's `walkthrough.md` artifact (`artifact-governance` Living Document badge + append-only ledger) using the template below. When working on a feature branch in a repository with a configured remote, probe `gh auth status`—if `gh` is authenticated, push the branch and open or update the PR (`gh pr create` / `gh pr edit`) using the brief as the PR body (letting the IDE/hook approval prompt serve as the push/PR safety gate, and holding **merge** strictly for human Mk1 Eyeball sign-off), then link both the live PR URL and `walkthrough.md` without re-summarizing. If `gh` or a remote is unavailable or unauthenticated, say so in one line and include the copy-ready Markdown cleanly without failing.
   - **Standalone PR draft request (no implementation milestone):** Output copy-ready Markdown directly in chat, or open/update via `gh pr create` / `gh pr edit` when asked.

---

## 2. PR Body Template

Use this structure verbatim:

```markdown
## Summary

<smallest visual that makes the key point clear—see references/visual-menu.md>

## Evidence

- **Before:** <screenshot, failing test output, or prior probe>
- **After:** <screenshot, passing test output, or verified probe>

<!-- Include when human visual/runtime sign-off is needed -->
### Mk1 Eyeball Walkthrough
1. <exact route, command, or file to open>
2. <concrete behavior or visual invariant to confirm>

<!-- Include whenever the PR adds or meaningfully refreshes docs/guides/blog posts with a dev/preview deploy -->
### Newly Added & Refreshed Docs (Preview Links)
- **Newly Added:** <Title> — <direct rendered dev/preview URL>
- **Refreshed:** <Title> — <direct rendered dev/preview URL>

## Merge Danger

**Door:** <one-way or two-way>

<optional: 1-2 sentences explaining rollback cost or irreversibility>

**Blast Radius:** <concise scope label, e.g., Isolated / Single-module / API-consumers / Cross-service>

<optional: concrete ramifications—layout shift, consumer breakages, downstream deploy order, migration notes>
```

---

## 3. Section Rules

### Summary

Read [references/visual-menu.md](./references/visual-menu.md) and pick the **smallest visual** that makes the key change immediately obvious:

- **Pseudocode** for logic or algorithm changes
- **Call tree** for runtime control flow
- **Component tree** for UI structure, state, and module boundaries
- **Shallow file tree** for file responsibility or broad refactors
- **Mermaid diagram** for component interaction, control flow, or data flow
- **Scoped `diff`** when the surrounding shape already exists and the delta is the point
- **Whole block** when most of the code is new or omitted context hides ownership/order

Place each visual immediately next to the short text it supports. Keep only load-bearing calls, files, props, states, and boundaries. Pick one visual—or a small pair for multi-part PRs—never all of them.
- **Plain-English Human Prose (Zero Code Confetti):** Write top-level summaries and `Mk1 Eyeball Walkthrough` steps in plain language using user-visible labels (button names, screen labels, observable behaviors)—never pack prose sentences with internal hex addresses, wire/audio IDs, class names, or build flags; keep code symbols and file paths in code blocks or a clearly separated technical layer list.
For large multi-slice or `/teamwork` milestones spanning multiple subsystems (>~10 files), pair the top-level flow diagram with a concise **Guided Tour by Layer** subsection linking each subsystem's key files, load-bearing formulas/contracts, and resolved audit findings so the reviewer can build a complete mental model before Mk1 Eyeball sign-off.

### Evidence (and Mk1 Eyeball Walkthrough)

Provide concrete proof that the change works, comparing **Before** and **After**:

- **S-tier (Visual / UI changes):** Before/After screenshots, recordings, or browser DOM verification captures when the environment supports it.
- **A-tier (Execution & Live Probes):** Test results, validator output, console output, or live dev/staging probe responses. For bug fixes or TDD changes, show the exact test case (or minimal pseudocode) that failed before and passes after.
- **Mk1 Eyeball Walkthrough:** Whenever a change affects rendered UI, CLI ergonomics, docs layout, or live operational endpoints, add a 2–4 step human inspection checklist (exact URL/command, expected state, edge case to eyeball) so the reviewer can sign off in under two minutes. Omit this subsection for purely internal refactors with comprehensive automated proof.
- **Newly Added & Refreshed Docs (Preview Links):** Whenever a PR adds or meaningfully refreshes user-facing documentation, guides, cookbooks, or blog articles and a dev/preview deployment exists, explicitly list every touched page in **both** the PR description and `walkthrough.md` linked directly to its rendered dev/preview URL (never only a root docs index or raw `.md` source path).

### Merge Danger

Force an honest assessment of reversibility and impact:

- **Door (`one-way` vs. `two-way`):**
  - **Two-way door:** Cheap and safe to roll back (`git revert`, config toggle, isolated additive change).
  - **One-way door:** Hard or impossible to reverse cleanly (destructive data/schema migration, dropped public API/contract, secret rotation, irreversible external side effect). State the rollback or mitigation plan explicitly.
- **Blast Radius:** Name the real scope of impact and enumerate concrete failure modes to watch for (layout shift, mobile responsiveness, consumer contract breakages, hook/CI gating regressions, or multi-repo merge ordering).
