# Planning Suite — P1~P6 Planning Chain + Orchestrator

[한국어 README](README.md)

> **The skills themselves are Korean-only** — instructions, prompts and output are in Korean. This page is an English overview.

> **Any AI can apply this from the URL alone.** Tell your assistant (Claude, ChatGPT, Gemini, Codex, …):
> "Apply this repository to my environment: https://github.com/rjs-zzz/planning-suite".
> It reads [INSTALL_FOR_AI.md](INSTALL_FOR_AI.md) and picks the method that fits (marketplace, install command, upload, or this-conversation-only).

A set of 7 Claude Skills that break the **entire strategic planning
process** — mid/long-term development plans, management plans,
business plans — into 6 sequential phases, each validated against
the ones before it.

Especially useful for **public-sector and government agency work** —
mid/long-term development plans, annual management plans, and
department-level business plans. The chain runs from environmental
scan through goal-setting, strategy options, feasibility review,
roadmap, and feedback loops, producing output in a consistent
government report format at every stage while automatically
validating consistency between phases.

## What's included

| Phase | Skill | Output |
|:---:|---|---|
| P1 Diagnose | `env-scanning-loop-p1` | Environmental scan (PEST · 3C · VRIO · SWOT) |
| P2 Goals | `goal-setting-loop-p2` | Mission/vision/OKR/KPI framework |
| P3 Strategy | `strategy-option-loop-p3` | Strategic initiative pool · ERRC · prioritization |
| P4 Review | `feasibility-review-loop-p4` | Feasibility screening (economics, legal, resources) |
| P5 Execute | `roadmap-design-loop-p5` | Roadmap · RACI · KPI rollout |
| P6 Feedback | `feedback-loop-p6` | Monitoring · contingency planning · cycle handoff |
| — | `planning-orchestrator` | **Control layer** — links, validates, and routes rollback across the 6 phases above |

`planning-orchestrator` is the only skill in the set that doesn't
write analysis itself (it does assemble the final plan). It takes each phase's output through a
**Q-Gate** (4-part check: schema, carry-forward, cross-reference,
regression signal) and, if something's off, determines exactly which
earlier phase needs to be revisited (with the rollback scoped to
what's actually affected).

## Quick start

1. **Install** — see [Install](#install). On Claude.ai you upload only the zips you need.
2. **Ask** in plain language (the skills and their output are Korean-only). If a skill does not trigger, prefix the request with its name.
3. **What to prepare** — only three things are required: what the plan is, which organization, and the period. Seven bundles of material are recommended and each has a stated fallback when missing: A mission/vision and parent plans, B recent performance figures, C current programs, D budget and resource ceilings, E org chart and fixed dates, F applicable regulations, G existing review bodies. Short runs stop only when a required input is missing; a full formal plan opens with up to five kickoff questions, asks again between phases when needed, and confirms the outline before assembly; a single formal phase waits for plan approval. The skills never invent figures, and record the input status at the top of each output.
   **Source folder** — plan quality is capped by input quality. Where the assistant can read local folders, point it at a folder holding *only* the material for this plan (not your whole work drive). The skills list the files before reading anything, set aside files whose names suggest patient or HR content, pre-check the rest for ID, account and card number formats, drop any file that matches, then read what remains into a **source ledger** (`[SRC-LEDGER]`, SRC numbers). These checks are a safety net, not a guarantee — keep personal-data files out of the folder, and supply figures as spreadsheets/CSV or with thousands separators (tables of bare numbers split only by spaces can be mistaken for ID numbers). Every later phase cites figures by ledger number, and the orchestrator's Q-Gate and assembly check compare them against the ledger values. Originals are read-only. Without folder access, upload several files at once or paste — the same ledger is built. For a full (formal-scale) plan with three or more needed bundles missing, performance or budget data among them, a kickoff question asks whether to gather material first or start now; no answer or "as recommended" means start now.
4. **Organization profile** — paste an `[조직 프로필]` block once; all seven skills read it, so you do not need to edit any SKILL.md.

**Frontier scan** — for formal-scale runs, or when you ask for it, each skill runs one bounded web search before the analysis for recent theory, research, cases and policy changes relevant to the matter (short runs skip it and note one line; the orchestrator's per-phase cap wins), using generalized queries only (no internal names or amounts). Only sources actually opened are cited, each judged adopt / reference / reject in an appendix. Say "탐색 생략" to skip or "탐색 강화" to widen it.

**Practical items in a formal plan** — a one-page action plan per initiative, a review of the previous plan, consultation results, stakeholder impact and response, anticipated Q&A (board, supervising body or external submissions), year-by-year targets, and a draft resolution for the board. Cells without source data stay `[확인 필요]` (to be confirmed); nothing is invented.

Mask personal and confidential data before uploading. One model performs both the work and the checks, so run important plans through `red-team` (problem-solver plugin) for an independent review and have a person re-check them.

## Why this set

The two most common failure modes in planning work: **output from an
earlier phase gets lost or contradicted by the time you reach a
later one**, and **a single planning request actually spans multiple
phases with no clear entry point**. This set is built to address
both directly.

- **Each phase stands alone**: P1–P6 can each run independently —
  pick just the one phase you need.
- **`[DATA-P○-OUTPUT]` interface**: P2–P6 each emit a structured
  block the next phase can pick up directly (P1 hands off the
  environmental-scan report itself instead of a block). If a session breaks,
  paste that block into a new one and continue.
- **Q-Gate + rollback control**: with the orchestrator running, if a
  problem discovered during P5 (execution) turns out to trace back to
  a P2 (goal-setting) error, only the affected parts get reworked —
  not the whole plan from scratch.
- **Assumption-labeling protocol**: when information is missing
  mid-run, the skill doesn't stop — it labels the gap
  (`[가정 A1]`) with a confidence level and rationale, and
  keeps going, so you can correct it after reviewing the finished
  draft.

## Install

> **One page for Claude · ChatGPT · Gemini** (Korean, shared with problem-solver): [INSTALL.md](https://github.com/rjs-zzz/problem-solver/blob/main/INSTALL.md)

### Claude Code — one-line install (recommended)

```
/plugin marketplace add rjs-zzz/planning-suite
/plugin install goal-setting-loop-p2@planning-suite
```

Install only the phases you need. For a full plan document, install the bundle, which pulls in all seven
(P1–P6, orchestrator): `/plugin install planning-suite-all@planning-suite`. While the bundle is
installed, single phases cannot be disabled; uninstall the bundle first — the seven plugins stay installed.

Available plugins: `env-scanning-loop-p1` `goal-setting-loop-p2`
`strategy-option-loop-p3` `feasibility-review-loop-p4` `roadmap-design-loop-p5`
`feedback-loop-p6` `planning-orchestrator` `planning-suite-all` (bundle)

What changes in Claude Code: outputs are saved to `outputs/YYYYMMDD_<topic>_<type>_v1.md` in the working folder
and the next phase reads them from there (no copy-paste of `[DATA-PN-OUTPUT]`); the orchestrator restores state
from `outputs/ORCH-STATE_<topic>.md`; P1's precision mode runs the PEST·3C·VRIO tracks as parallel sub-agents.
Formal-scale runs gather evidence in parallel through problem-solver's `evidence-researcher` sub-agent (Sonnet, read/search only);
the orchestrator can optionally delegate each phase to a sub-agent (delegation mode) and runs an independent red-team check
on the assembled plan with a different model. If confidential material is included, only a redacted copy is sent, and only after you approve it.

Third-party marketplaces do not auto-update by default: open `/plugin` → **Marketplaces**, select `planning-suite`, and choose **Update marketplace** or **Enable auto-update**.

### Claude.ai (web/desktop/mobile) — upload only what you need

Download the zips you need from [`dist/`](dist/) (one per skill, e.g. `dist/goal-setting-loop-p2.zip`) and upload each as-is on the Skills upload screen (do not unzip or re-zip). For a new version, download and re-upload. The menu path varies by plan and date — see the [official guide](https://support.claude.com/en/articles/12512180). If you installed from the marketplace instead, check for updates on the marketplace management screen.

### ChatGPT · Gemini — same zip files

ChatGPT and Gemini read the same SKILL.md format (the Agent Skills standard). Use the zips in [`dist/`](dist/) as they are.

| AI | How |
|---|---|
| ChatGPT | Skills → Create → Upload from your computer, then upload the zips you need |
| Gemini (web gemini.google.com · Mac app) | Customize → Skills → Upload. If the zip is refused, unzip it and upload the whole skill folder |
| Gemini CLI | `gemini skills install https://github.com/rjs-zzz/planning-suite.git --path plugins/<name>/skills/<name>` (e.g. `<name>` = `goal-setting-loop-p2`) |

- To invoke: `@skill-name` in ChatGPT, `/skill-name` in Gemini. Both may also pick the skill on their own when the request matches.
- **ChatGPT business workspaces** (Business · Enterprise): an admin picks the workspace in the Admin Console, then Plugins → Add → Import marketplace;
  it then **syncs once a day** ('Sync now' applies changes immediately). The Claude-format marketplace file is read as is.
- ChatGPT personal: desktop app → Plugins → Add → Add a marketplace → `rjs-zzz/planning-suite`.
- **Gemini does not sync from GitHub** — uploaded skills stay as uploaded; re-upload after changes. Gemini CLI has no documented update command; reinstall.
- Full per-AI steps: [INSTALL_FOR_AI.md](INSTALL_FOR_AI.md).
- When moving a document to another company's AI, generalize organization and personal names and leave out confidential originals.
- Menu names and support change with each vendor's updates (as of 2026-11).
- Hand-offs between phases work in any AI: paste the `[DATA-PN-OUTPUT]` block into the next phase's conversation.

### See the output before installing

Real output samples live in [`examples/`](examples/).

- [P2 goal system output with its DATA block](examples/01_p2-goal-system.md)
- [Q-Gate rollback ruling with scoped re-propagation](examples/02_qgate-rollback.md)
- [First reply to a new plan — source ledger, operating plan, kickoff questions](examples/03_intake-통합모드.md)

## Usage

**When you need the full plan**: call `planning-orchestrator`. It
checks what you already have (e.g., an existing environmental scan)
to suggest a starting point, calls the phase skills in sequence, then assembles
the approved outputs into one plan document.

**When you only need one phase**: call that phase skill directly.
E.g., "run a SWOT analysis for our organization" triggers
`env-scanning-loop-p1` on its own.

**When you just need a single decision** (choose A or B, go/no-go):
this isn't the right set — use the separately published
`problem-solver` skill instead. That one's for a standalone
judgment call, not a component of a larger planning document.
During planning work, a Phase skill delegates a single judgment to
problem-solver (only on user request or for a decision-critical
one-way issue) and inherits the returned `[DATA-PS-OUTPUT]` block.

**When you need an independent review of a finished plan**: use the
`red-team` skill bundled in the `problem-solver` plugin. Q-Gate is a
consistency check run by the same model in the same conversation, not an
independent review. Paste the finished plan into a **new conversation
outside the project**, pick a **different model**, and say "red-team으로";
the five-axis critical review attacks the document as written and returns an
`[RT-RETURN]` block (it does not rewrite the document).

## Structure

```
planning-suite/
├── .claude-plugin/
│   └── marketplace.json                # Marketplace catalog (8 plugins: 7 skills + bundle)
├── .github/workflows/
│   └── validate.yml                    # Checks on every push and PR
├── plugins/
│   ├── env-scanning-loop-p1/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── agents/                     # Claude Code only — pest / market / vrio-analyst sub-agents
│   │   ├── evals/                      # Automated test cases (same layout in the other plugins)
│   │   └── skills/env-scanning-loop-p1/
│   │       ├── SKILL.md
│   │       ├── agents/                 # PEST, 3C (market), VRIO role files; gate and cross-analysis rules (orchestrator)
│   │       ├── references/             # 4 copies from shared/
│   │       └── templates/              # Scan report (env_report), gate table (gate_check)
│   ├── goal-setting-loop-p2/           # references/frameworks.md — Golden Circle, BSC, OKR
│   ├── strategy-option-loop-p3/        # references/frameworks.md — ERRC, portfolio, scoring
│   ├── feasibility-review-loop-p4/     # references/frameworks.md — 3-axis score, total cost, resource totals
│   ├── roadmap-design-loop-p5/         # references/frameworks.md — milestones, RACI, KPI rollout
│   ├── feedback-loop-p6/               # references/frameworks.md — PDCA, double-loop, contingency, check mode
│   ├── planning-orchestrator/
│   │   └── skills/planning-orchestrator/
│   │       ├── SKILL.md
│   │       ├── references/
│   │       │   ├── qgate_checklists.md     # Phase and assembly gate criteria
│   │       │   ├── intake_master.md        # Material bundles A–G
│   │       │   ├── interview_bank.md       # Kickoff and phase-boundary questions
│   │       │   └── delegation_parallel.md  # Delegation and parallel rules (plus 4 copies from shared/)
│   │       └── templates/
│   │           ├── dashboard_template.md   # Control dashboard, state ledger
│   │           └── plan_document_template.md # Plan assembly outline and rules
│   └── planning-suite-all/             # Bundle — installs the seven above, no skill of its own
├── dist/                               # 7 zips for web upload (built by tools/build_dist.py)
├── shared/                             # Shared references (copied into each skill)
│   ├── frontier_scan.md                # Frontier-scan procedure
│   ├── lens_review.md                  # Perspective check (no debate rounds)
│   ├── parallel_verify.md              # Parallel evidence and external review rules
│   └── source_intake.md                # Intake, personal-data pre-check, source ledger
├── COMMON_CONTROLS.md                  # Source of the shared control block
├── evals/                              # Test cases (cases.md), fictional fixtures/, results/
├── examples/                           # Output and intake samples
├── tools/                              # sync_common.py · build_dist.py · build_evals.py · validate.py
├── INSTALL_FOR_AI.md                   # Guide read by an AI given only this URL
├── README.md
├── README.en.md
├── CHANGELOG.md                        # Changelog
├── MAINTENANCE.md                      # Monthly improvement procedure
├── improvement_inbox.md                # Improvement inbox and verified trends
├── CLAUDE.md                           # Repository working rules
└── LICENSE
```

## Notes on use

- **Customizing for your organization**: the easiest way is to paste an
  `[조직 프로필]` block. To set it for everyone, edit the "상시 적용 맥락"
  (standing context) section in each phase skill's SKILL.md with your laws,
  stakeholders and evaluation framework.
- **BSC perspective**: P2 defaults to the public-sector BSC variant
  (public value at the top of the causal chain). For a for-profit /
  revenue-driven context, SKILL.md includes guidance for switching to
  the standard BSC (financial perspective at the top).
- **Language**: all 7 skills are Korean-only. Every instruction,
  framework rule, and output template is written in Korean, and the
  output format follows Korean government report conventions
  (lead-with-conclusion, bulleted structure, 【 】 heading system).
  To use these in English, you'd need to translate each SKILL.md's
  "출력 표준" (Output Standard) section plus the references and
  templates yourself.
- **Sub-agent scope**: "perspectives"/"agents" in each skill mean role switching (internal reasoning) — one draft is checked once per perspective, with no debate rounds (`shared/lens_review.md`). P1 precision mode runs the three tracks once in parallel and the main session cross-links them (no dual run). Real sub-agents are used
  mainly at formal scale: evidence tracks (3+ tracks needing 3+ searches each), P1 precision mode, the orchestrator's
  optional delegation mode, P4 batches and fact-check tracks, and the independent red-team run. Asking for parallel
  collection ("병렬로") or a red-team run uses them at any scale. Judgement stays in the main session,
  and sub-agents never spawn sub-agents.
  Delegating to the same model just to re-check a result is disallowed.

## License

MIT License — free to use, modify, distribute, and use commercially.
Attribution isn't required, but it's appreciated.
