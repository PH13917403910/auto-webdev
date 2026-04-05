# auto-webdev

**Autonomous website development protocol for [Cursor](https://cursor.sh) Agent** — inspired by [Andrej Karpathy's Autoresearch](https://github.com/karpathy/autoresearch).

Human writes one file (`requirements.md`), then walks away. The agent scaffolds the project, implements features one by one, evaluates each against a build pipeline (`tsc` + `next build`), keeps or reverts, and never stops until every feature is done or skipped.

---

## Origin & Philosophy

This skill adapts the core insight from **Andrej Karpathy's [Autoresearch](https://github.com/karpathy/autoresearch)** — an autonomous research loop where an LLM agent iteratively improves a `train.py` file, evaluated by an objective metric (`val_bpb`), with automatic keep/revert decisions — to the domain of **full-stack website development**.

| Concept | Autoresearch | auto-webdev |
|---------|-------------|-------------|
| Human input | `program.md` | `requirements.md` |
| Editable scope | Single file (`train.py`) | Per-feature multi-file scope |
| Evaluation metric | `val_bpb` (single number) | `tsc` + `next build` (binary pass/fail) |
| Iteration unit | One experiment (~5 min) | One feature |
| Keep condition | `val_bpb` decreased | All quality gates pass |
| Revert mechanism | `git reset` | `git checkout .` |
| Progress log | `results.tsv` | `progress.tsv` |
| Stop condition | Never (manual interrupt) | All features done |
| Composition | None (single domain) | Dynamic sub-skill composition |

The key adaptation: while Autoresearch operates on a single file with a continuous numeric metric, auto-webdev handles multi-file web projects with binary quality gates (type-check + build), feature-level atomicity, and dependency-aware ordering.

## How It Works

### The Autonomous Loop

```
┌─────────────────────────────────────────────┐
│              requirements.md                 │
│         (Human's only input)                 │
└──────────────────┬──────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│  Phase 0: SCAFFOLD                           │
│  Parse requirements → Init project →         │
│  Install deps → Apply design → Gate check    │
└──────────────────┬───────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│  Phase 1: FEATURE LOOP                       │
│  FOR each feature:                           │
│    1. Analyze dependencies                   │
│    2. Plan file changes                      │
│    3. Implement                              │
│    4. Evaluate (tsc + build)                 │
│       ├─ Pass → commit + log "keep"          │
│       ├─ Fail → retry (≤3x)                 │
│       └─ 3x fail → revert + log "crash"     │
│    5. Next feature                           │
│  NEVER STOP until all features attempted     │
└──────────────────┬───────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│  Phase 2: INTEGRATION                        │
│  Route check → Cross-feature wiring →        │
│  Retry crashed/deferred features             │
└──────────────────┬───────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│  Phase 3: POLISH                             │
│  Responsive → Accessibility → Performance    │
└──────────────────┬───────────────────────────┘
                   ▼
┌──────────────────────────────────────────────┐
│  Phase 4: DEPLOY                             │
│  Dockerfile → Build gate → Ready to ship     │
└──────────────────────────────────────────────┘
```

### Three-Layer Architecture

| Layer | Name | What it does |
|-------|------|-------------|
| 1 | **Protocol** (this skill) | Defines the autonomous loop, quality gates, rollback rules, progress tracking |
| 2 | **Capabilities** (sub-skills) | Scaffolding, design systems, realtime, deploy — composed per project |
| 3 | **Domain Knowledge** (LLM) | SaaS patterns, e-commerce, dashboards — implicit from training data |

auto-webdev defines **Layer 1 only**. It orchestrates Layer 2 sub-skills based on what `requirements.md` declares, and relies on Layer 3 for anything not covered by an explicit skill.

## Install

### Option A: User-level (applies to all projects)

```bash
git clone https://github.com/PH13917403910/auto-webdev.git /tmp/auto-webdev
mkdir -p ~/.cursor/skills/auto-webdev
cp /tmp/auto-webdev/SKILL.md ~/.cursor/skills/auto-webdev/
rm -rf /tmp/auto-webdev
```

### Option B: Project-level (shared via git)

```bash
mkdir -p your-project/.cursor/skills/auto-webdev
cp SKILL.md your-project/.cursor/skills/auto-webdev/
```

### Option C: As part of cursor-skills collection

auto-webdev is also available in the [cursor-skills](https://github.com/PH13917403910/cursor-skills) collection alongside other composable skills.

## Quick Start

### 1. Create `requirements.md`

Place a `requirements.md` file at your project root (or provide enough detail for the agent to generate one). See the [full template](#requirementsmd-template) below or check [`examples/`](./examples/) for ready-to-use examples.

### 2. Trigger the agent

In Cursor, simply tell the agent:

> "Here's my requirements.md — build this project autonomously."

Or reference the skill explicitly:

> "@auto-webdev Build the project based on requirements.md"

### 3. Walk away

The agent will:
- Scaffold the project
- Implement each feature, evaluating against `tsc --noEmit && next build`
- Keep passing features, revert failing ones (after 3 retries)
- Wire features together in an integration phase
- Polish for responsive, accessibility, and performance
- Generate deployment config

You'll find a `progress.tsv` at the project root tracking every decision.

## requirements.md Template

This is the human's **only input** — analogous to Autoresearch's `program.md`.

```markdown
# Project Name

## Meta

| Key | Value |
|-----|-------|
| type | saas / landing / dashboard / e-commerce / blog / interactive / portfolio / docs |
| framework | next.js |
| styling | tailwind-v4 |
| design | dark-glass / apple-light / custom |
| deploy | railway / vercel / static / none |

## Capabilities

- [ ] realtime
- [ ] auth
- [ ] database
- [ ] email
- [ ] pdf
- [ ] 3d-webgl
- [ ] payment
- [ ] file-upload
- [ ] i18n

## Routes

| Route | Purpose | Access |
|-------|---------|--------|
| `/` | Landing page | public |
| `/dashboard` | Main dashboard | auth |

## Data model (optional)

### User
- id: string (uuid)
- email: string
- role: "user" | "admin"

## Features

1. Feature A — description
2. Feature B — description
3. Feature C — description

## Constraints (optional)

- Mobile-first responsive design
- Lighthouse performance >= 90
```

**Required sections**: Meta, Capabilities, Routes, Features
**Optional sections**: Data model, Constraints

## Capability → Sub-Skill Mapping

When `requirements.md` declares a capability, auto-webdev composes the corresponding sub-skill:

| Declaration | Sub-skill | What it provides |
|-------------|-----------|-----------------|
| `framework: next.js` | [@nextjs-app-scaffold](https://github.com/PH13917403910/cursor-skills) | Project init, App Router, TypeScript, custom server |
| `design: dark-glass` | [@dark-glass-ui](https://github.com/PH13917403910/cursor-skills) | Dark glassmorphism design tokens + components |
| `design: apple-light` | [@dark-glass-ui](https://github.com/PH13917403910/cursor-skills) (Variant B) | Light variant — swapped color tokens |
| `capability: realtime` | [@realtime-state-sync](https://github.com/PH13917403910/cursor-skills) | Socket.io three-layer architecture |
| `deploy: railway` | [@railway-docker-deploy](https://github.com/PH13917403910/cursor-skills) | Multi-stage Dockerfile + Railway CLI |
| `type: interactive` | [@interactive-workshop-site](https://github.com/PH13917403910/cursor-skills) | Stage-driven FSM patterns |

Capabilities **without** a matching sub-skill are implemented using Layer 3 (LLM knowledge) — the agent applies standard patterns for auth, database, email, payment, etc.

## Quality Gates

| Gate | When | Pass condition | On failure |
|------|------|----------------|------------|
| `tsc --noEmit` | After every feature | 0 type errors | Fix (≤3 retries), then revert |
| `next build` | After every feature | exit 0 | Fix (≤3 retries), then revert |
| Route reachability | Phase 2 | All declared routes render | Fix wiring |
| Lighthouse perf | Phase 3 (if constraint) | Score ≥ threshold | Optimize |
| `docker build` | Phase 4 (if applicable) | exit 0 | Fix Dockerfile |

The first two gates are **hard gates** — equivalent to `val_bpb` in Autoresearch. Failure after 3 retries triggers a full revert (`git checkout .`).

## Progress Tracking

The agent maintains a `progress.tsv` file (analogous to Autoresearch's `results.tsv`):

```
phase     feature      commit    status    description
scaffold  -            a1b2c3d   pass      initial project structure
feature   User Auth    b2c3d4e   keep      email/password auth with JWT
feature   Dashboard    c3d4e5f   keep      stats cards + activity feed
feature   CRUD         d4e5f6g   crash     circular dependency after 3 retries
feature   Realtime     -         deferred  depends on crashed CRUD
feature   Export       e5f6g7h   keep      CSV + PDF export
feature   CRUD         g7h8i9j   keep      retry in integration - fixed
feature   Realtime     h8i9j0k   keep      dependency resolved
integration  -         i9j0k1l   pass      navigation wiring
polish    -            j0k1l2m   pass      responsive + a11y
deploy    -            k1l2m3n   pass      Dockerfile ready
```

Valid statuses: `pass` | `keep` | `discard` | `crash` | `deferred` | `skip`

## Error Handling

The agent **never stops on error**. Every error has a resolution path:

| Scenario | Action |
|----------|--------|
| Build failure (tsc or next build) | Parse error → fix → re-evaluate (≤3 retries) |
| 3 retries exhausted | `git checkout .` → log `crash` → next feature |
| Runtime error (doesn't break build) | Defer to Phase 2 (Integration) |
| Dependency feature crashed | Mark `deferred` → retry in Phase 2 |
| npm install failure | Retry with `--legacy-peer-deps` or find alternative |
| Sub-skill not found | Fall back to Layer 3 (LLM knowledge) |

## Feature Decomposition Guide

Each feature maps to **one commit**. Guidelines:

- **Atomic** — fully passes quality gates or fully reverted, no partial commits
- **Self-contained** — each feature adds value independently
- **Right-sized** — if >10 files, consider splitting in `requirements.md`
- **Dependency-ordered** — list dependencies first; the agent respects ordering

## Project Structure

```
auto-webdev/
├── SKILL.md              # The Cursor Agent Skill definition (core protocol)
├── README.md             # This documentation
├── LICENSE               # MIT License
└── examples/
    ├── saas-dashboard.md # SaaS dashboard requirements example
    └── landing-page.md   # Landing page requirements example
```

## Acknowledgments

This project is directly inspired by **[Andrej Karpathy](https://karpathy.ai/)**'s **[Autoresearch](https://github.com/karpathy/autoresearch)** — an autonomous research agent that iteratively improves ML training code using an objective evaluation metric. auto-webdev adapts this paradigm from ML research to full-stack web development, replacing `val_bpb` with `tsc + next build` as the quality gate, and extending the single-file scope to multi-file feature-level atomicity.

Key ideas borrowed from Autoresearch:
- **`program.md` → `requirements.md`**: A single human-authored specification drives all autonomous work
- **Objective evaluation**: Automated metrics (not human judgment) decide keep vs. revert
- **`results.tsv` → `progress.tsv`**: Transparent logging of every iteration outcome
- **Never-stop loop**: The agent runs to completion without human intervention

## Related Projects

- [cursor-skills](https://github.com/PH13917403910/cursor-skills) — The full collection of composable Cursor Agent Skills (including sub-skills that auto-webdev orchestrates)
- [Autoresearch](https://github.com/karpathy/autoresearch) — Karpathy's autonomous ML research agent that inspired this project

## License

MIT — see [LICENSE](./LICENSE) for details.
