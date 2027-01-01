# Operational, UI/DOM & Verification Guardrails

Generalized architectural guardrails for [architecture-review](../SKILL.md). Consult this reference whenever auditing or designing developer toolchains (`Justfile`), CLI automation, production UI/web surfaces, browser verification suites, or technical specification docs.

---

## 1. Modular `Justfile` Architecture & Guidance Banners

When a repository uses `just` (or a comparable task runner) for developer and operator workflows:

- **Modular Subfiles:** Keep the root `Justfile` lean (`<80–100` LOC) as an orchestrator (`set shell`, `set dotenv-load`, `import` declarations) delegating to focused subfiles under `just/` (e.g., `preflight.just`, `quality.just`, `dev.just`, `vcs.just`, `deploy.just`, `release.just`), each well under ~300 LOC.
- **Safe vs. Gated Group Decoupling:** Never mix read-only inspection and mutating/destructive actions behind a single parameterized recipe.
  - Isolate read-only recipes (`status`, `diff`, `check`, `probe`) in safe groups (e.g., `[group('vcs: safe')]`, `[group('ops: safe')]`) so humans and agents can inspect freely.
  - Isolate mutating or destructive recipes (`commit`, `merge`, `deploy-prod`, `release`, `prune-all`) in gated groups (`[group('vcs: gated')]`, `[group('ops: gated')]`) protected by native `[confirm('...')]` guards.
- **Point-of-Action Guidance Banners:** Print concise directional beacons directly from toolchain recipes and helper scripts (showing the verified state and exact next command) rather than stuffing long procedural checklists into `AGENTS.md`.
- **Explicit Safe `[default]` Recipe:** Always declare an explicit `[default]` `[group('help')]` `default:` recipe running `@just --list` (with an optional short compass banner) so bare `just` never executes builds, tests, or the first imported recipe.
- **Graceful Multi-Process Dev Teardown:** In dev-stack recipes spawning background servers, invoke binaries directly (avoiding nested `npm run` signal noise), detach interactive raw-TTY modes (`</dev/null`, e.g., Wrangler `--show-interactive-dev-session=false`), trap `INT`/`TERM` to signal each child process tree (`pkill -TERM -P` + `kill`), and `wait` with a bounded fallback before exiting `0`.
- **Variadic CLI Passthroughs (`[positional-arguments]`):** For `just` recipes forwarding `*args` to an underlying CLI, annotate `[positional-arguments]` and expand `"$@"` instead of unquoted `{{args}}` so quoted arguments containing spaces are never word-split.

---

## 2. Non-Interactive CLI Execution Invariant

Agent runs and CI pipelines stall indefinitely when child processes block waiting for interactive terminal input (`Proceed? [y/N]`, package download prompts, pager traps).

- Pass explicit non-interactive flags and environment variables on automated invocations:
  - `just --yes <recipe>` for `[confirm(...)]`-gated recipes (once the human has explicitly authorized the action).
  - `npx --yes` (or `-y`) to avoid interactive package-install prompts.
  - `CI=true` and `DEBIAN_FRONTEND=noninteractive` for package managers, installers, and build tools.
  - `--no-pager` / `GIT_PAGER=cat` for commands that might spawn a pager.

---

## 3. Zero-Mock Production Boundary & Fail-Closed Empty States

- **No Synthetic Data in Production Surfaces:** Production UIs, dashboards, APIs, and CLIs must never import, define, or silently fall back to hardcoded mock datasets, dummy cryptographic keys, fake trend lines, or synthetic scores. Keep simulators, chaos generators, and demo datasets strictly isolated to dedicated docs playgrounds or offline test fixtures.
- **Fail-Closed Empty States:** When an upstream endpoint is offline, uninitialized, or returns an empty collection:
  1. Surface the authentic state explicitly (`NO DATA`, `UNAVAILABLE`, `STANDALONE`, or `PENDING`).
  2. Render a clear empty-state card or status message explaining *why* data is absent and *how* to remediate or connect it.
  3. Lock or disable downstream actions (such as badge/credential export or submit controls) whenever prerequisites are unmet.
- **Validate-Before-Write Batches & Reversible Bulk Actions:**
  - In multi-record mutations (delete/tombstone + insert), validate *every* incoming record before executing the first destructive write so partial failures never leave orphan deletes.
  - In preview-and-apply replacement UIs, scope deletions strictly to existing records affected by the user's checked selections and disable submission when nothing is selected.
  - Pair bulk-seeding or template-stamping actions with an explicit, confirmed **Clear / Reset** affordance so users can undo a wrong bulk selection in one step instead of deleting items manually.

---

## 4. Safe DOM Construction (Zero Unsafe HTML / Inline Handlers)

For any client-side UI rendering API responses, query parameters, markdown metadata, or user-supplied values:

- **Construct DOM programmatically:** Build elements with `document.createElement(...)`, assign text via `.textContent` (never HTML parsing), set attributes explicitly via `setAttribute(...)`, and bind behaviour via `addEventListener(...)`.
- **Prohibited sinks for external/dynamic data:** Never interpolate API or user data into `.innerHTML`, `.outerHTML`, `insertAdjacentHTML(...)`, `document.write(...)`, D3/jQuery `.html(...)`, framework raw-HTML directives (`v-html`, `dangerouslySetInnerHTML`), or inline event attributes (`onclick="..."`, `onerror="..."`).
- **Allowlisted URLs & Relative Link Parity:** Before assigning dynamic `href` or `src` attributes, validate the parsed URL scheme against an explicit allowlist (`http:` and `https:`) to block `javascript:`, `data:`, `vbscript:`, control-character, and protocol-relative (`//`, `/\`) injection. When permitting relative navigation links (`allowRelative`), explicitly handle scheme-less relative paths (rejecting any `:` before the first `/`, `?`, or `#`) so sibling routes (`viewer.html?...`) do not silently degrade to `#`. Whenever interpolating a sanitized URL into an `innerHTML` attribute template, wrap it in attribute escaping (`escapeAttr`) to neutralize HTML entity-decoded schemes (`javascript&colon;`).
- **DOM Text-Node Highlighting:** Never inject highlight or annotation markup (`<mark>`) via repeated string `split`/`join` or regex replacement over already-escaped HTML—quotes matching attribute names or tag tokens (`class`, `title`, `=`) corrupt markup. Split DOM `Text` nodes and insert `document.createElement('mark')` nodes instead.
- **Imperative SVG / Interactive Chart Hygiene:**
  - **Preserve tap targets across pointer gestures:** Never tear down and rebuild interactive nodes inside `pointerup` when movement stayed below the drag threshold—detaching the target between `pointerup` and native `click` silently breaks taps in real browsers. Cover full `pointerdown → pointermove → pointerup → click` flows in tests.
  - **Restore keyboard focus across redraws:** Capture `document.activeElement` (by stable identifier) before full SVG/DOM redraws and restore focus (`preventScroll: true`) afterward so keyboard users are not dropped to `<body>`.
  - **Scale proportionally & assert spatial orientation:** Size chart geometry proportionally to container bounds rather than hard pixel ceilings, and lock critical spatial orientations (e.g., cardinal axis positions) with coordinate assertions in unit tests.
  - **Geometry-following focus & opaque focal tracks:** Suppress rectangular SVG bounding-box outlines on clicked interactive paths (`:focus { outline: none }`) while preserving a geometry-following `:focus-visible` highlight (stroke + glow). When placing charts over rich or dynamic canvas backgrounds, use opaque focal track surfaces so background gradients do not bleed into data segments.

---

## 5. Automated Browser Verification Gate

Pure HTTP 200 probes (`curl`, `httpx`) verify static serving and routing only—they miss ES module import errors, runtime `ReferenceError` / `TypeError` crashes, broken hydration, and unloaded assets.

Before presenting web UI, dashboard, or static documentation changes for human sign-off (Mk1 Eyeball Review), run an automated headless browser check (e.g., Playwright):

1. **Zero Uncaught Runtime Errors:** Attach `page.on("pageerror", ...)` (and check `console` error messages) across every exercised route and assert **zero** uncaught exceptions.
2. **Substantive DOM Mount:** Query the primary content root and assert meaningful rendered content (non-empty text, real mounted components—not blank shells or stuck loading spinners).
3. **Playwright Lazy-Image Scroll Verification:** Browsers defer loading `<img loading="lazy">` elements until they enter the viewport. Always scroll each target image into view (`img.scrollIntoView()` or Playwright's `locator.scrollIntoViewIfNeeded()`) and wait for load **before** asserting `img.complete && img.naturalWidth > 0`. Asserting without scrolling produces false failures or forces teams to skip image checks.
4. **Route & Viewport Sanity:** Exercise key deep-links, anchor navigation, and desktop/mobile viewports; after URL-sanitization or ES-extraction refactors, explicitly assert rendered deep-links resolve to real target routes rather than degraded `#` fallbacks. Scope fixed-viewport app shells with container selectors (such as `body:has(.app-shell)`) so landing pages and docs retain unconstrained natural document scrolling.
   - **Zero Unintended Overflow & Duplicate Controls:** Assert `scrollWidth <= innerWidth` on mobile (`~390px`) and verify single-screen app views fit cleanly inside standard desktop viewports (`1440×900`) without gratuitous few-pixel scrollbars. Use `minmax(0, 1fr)` grid tracks plus `min-width: 0` on grid children containing `<pre>` blocks or scrollable tab strips so `1fr`'s implicit `min-content` floor never blows past mobile widths, and assert `pre.scrollWidth <= pre.clientWidth` on featured landing/hero code cards at desktop (`1440×900`). Inspect both breakpoints to confirm shell chrome (rail/header) and page toolbars never render duplicate triggers for the same drawer or action.
   - **SPA History Anchor & Filter Recovery:** On `history.pushState`-based SPAs with filtered or collapsible sections, bind anchor-unhide / filter-reset handlers to **both** `hashchange` and `popstate` so browser Back/Forward jumps never land on hidden sections, and reset scroll position (`window.scrollTo(0, 0)`) at initial document paint rather than after async background metadata fetches.
   - **Modal Viewport Fit & Dark Native Chrome:** Visually inspect primary create/edit modals while open on laptop viewports (`~1280×800`) to confirm they fit without an internal vertical scrollbar in their default state; keep dense secondary editors behind an in-place segmented mode toggle (e.g., `Presets | Fine-tune`) or compact progressive disclosure so opening secondary controls does not blow out modal height, and declare `color-scheme: dark` on dark-theme roots so native form controls and fallback scrollbars match the surface.
   - **Conflict-Free Create Defaults & Human-Readable Validation:** Opening a create dialog on an already-populated resource should default to a valid, non-conflicting initial value rather than greeting the user with an immediate validation error, and validation messages must fall back to a human-readable placeholder (e.g., `"New item"`) instead of exposing raw internal UUIDs/IDs when a label field is empty.
5. **Dual-Surface & CIEDE2000 CVD Palette Verification:** Never trust hand-picked hex codes for dark/light themes or color-vision-deficiency palettes by eye—and never rely on CIE76 Euclidean Delta-E alone, which overstates blue/violet separation under red-weak vision. Verify WCAG contrast against *every* real card surface (including softened light neutrals) and pairwise **CIEDE2000 (`ΔE00`)** under Machado (2009) CVD simulation, locking thresholds in a Tier 2 unit test; where color semantics are subjective, pair validated presets with user-customizable swatches that auto-derive contrast-safe strokes and labels. When styling `body` with dynamic gradients, inspect the rendered screenshot (not just CSS variables) in both Light and Dark modes to confirm no opaque layout shell (`bg-background`) masks the canvas.
6. **Zero-Loss Progressive Disclosure (UI Decluttering):** When simplifying a busy interface, map every existing control, metric, and warning from its current surface to its new on-demand home (popover, slide-over drawer, hover/focus row action with touch-tap fallback) before editing code—hide noise, never silently delete capabilities.
7. **Isolated E2E Preview Port:** Never point Playwright or browser E2E `webServer` configs at the same default port as the interactive dev server (`3000`, `4321`, `5173`) with `reuseExistingServer: true`—assign a dedicated E2E preview port (e.g., `4322` / `4398`, `reuseExistingServer: false`) so automated verification always tests the real built bundle without colliding with a human's live dev session.
8. **State-Switch Layout Stability (`0px` Wobble Check):** On stateful tabs, carousels, or detail switchers, measure container bounding-box height across *every* state at both laptop (`1280×800`) and desktop (`1440×900`) viewports so copy wrapping never introduces vertical reflow wobble.
9. **Rendered Visual Physics & Non-Additive Polish:** Inspect actual rendered screenshots rather than trusting CSS math—translucent warm `rgba(...)` overlays over dark obsidian muddy into olive-brown (prefer opaque intermediate mats or higher-saturation strokes), and platform Unicode emojis (`⏩`, `🔊`) render as colored sticker boxes inside monochrome controls (prefer geometric glyphs or inline SVG). When polishing a flat or busy UI, refine lighting, proportion, contrast, or subtraction before adding extra outer borders or redundant telemetry bars.

---

## 6. Documentation & Spec Table Clarity

When reviewing architecture docs, RFCs, benchmarks, or operator runbooks:

- **Plain-English Companion Explanations:** Whenever a document introduces dense mathematical formulas, protocol constants, scoring equations, or multi-column parameter lattices, pair it with a concise **plain-English companion explanation** stating what the metric or constraint means in practice. Keep raw internal formulas out of top-of-funnel summaries until context is established.
- **Separate Minimum vs. Recommended Hardware Rows:** In sizing, deployment, and capacity tables, always present **Minimum Hardware** (the absolute floor required to run) and **Recommended Hardware** (the target production envelope) as **separate, explicitly labelled rows** so operators never confuse a minimum floor with a production target.
- **Genuine Schematics & Visible Captions:** Prefer concrete structural diagrams (data flows, state machines, sequence diagrams, topologies) with visible descriptive captions explaining what the graphic shows—never dump generic bullet lists into decorative boxes with arrows.
