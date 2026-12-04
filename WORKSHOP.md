# WORKSHOP.md — the control room for font-wizard

**Read this first, then `BOARD.md`, then `HANDOFF.md`.**
This file is the one place that says how this foundry runs: where work
stands, where it queues, which pipeline builds a font, and what rules
never bend. It adapts the workshop/studio system from the owner's
women's sports league game to this repo — same discipline, font-foundry
shape.

- **Repo:** `mhvnsnt/font-wizard` — PUBLIC, MIT license, default branch `main`
- **What it is:** a free, open-source custom font foundry. Build, federate,
  and ship font packs with free tools and free APIs — no paid software.
- **Verified state (2026-12-04):** main head `cae29a693f8234906fba38e604ede22c45539494`
  (merge of PR #21, league font packs, 2026-12-04). Repo size ~1.2 GB —
  the `fonts/` collection is the bulk. No releases, no tags yet.
- **Owner:** mhvnsnt. He is the boss. Direct, work-first reporting.
  Branch → PR → merge, always. Never push to `main` directly.

## The map — where everything lives

| Need | File |
|---|---|
| Who is working on what right now | `BOARD.md` |
| What is queued, in what order | `WORK_QUEUE.md` |
| How a font is built, step by step | `PIPELINES.md` |
| Which tools, which versions, how to run them | `TOOLCHAIN.md` |
| How an agent picks up, works, and lands a job | `AGENT_WORKFLOW.md` |
| How this repo measures against 2026 studio practice, honestly | `INDUSTRY_STANDARD.md` |
| Pickup state (what's done / in progress / blocked) | `HANDOFF.md` |
| Standing agent laws (anti-clobber, no-data-loss, pull-in-first) | `AGENTS.md` |
| The foundry pipeline, original doc | `docs/FONT-PACK-PIPELINE.md` |
| Free art/editing stack notes | `TOOLS.md` |

## What is in the foundry right now (verified 2026-12-04)

Families in `fonts/`, each with its TTF, README, specimen, and PNG pack
unless noted:

- `fonts/trippy-drippy-wizard/` — Trippy Drippy Wizard
- `fonts/block-burner/` — Block Burner (+ commercial video)
- `fonts/bush/` — Bush (+ 4 commercial videos, frame sets)
- `fonts/bush-v2/` — Bush V2 (+ commercial videos)
- `fonts/magnolia-square/` — Magnolia Rune + Iron Magnolia (build/ and v2/ inside)
- `fonts/bush-font-pack.zip` — the Bush pack as shipped zip (~923 KB)
- `fonts/league-packs/` — league font-pack index files only
  (`FONT_PACK.md`, the HellHounds note + Canterbury EULA copy, the library
  index). **No league font binaries are in this repo yet** — see the queue.

Code: `pipeline/` (9 build scripts), `api/` (Google Fonts / Fontsource /
federate), `tools/` (art-stack, fetch, gemini-editor, watermark-removal),
`assets/`, `docs/` (6 docs). Only CI today: `.github/workflows/no-deletion-guard.yml`.

## Hard gates — never bend these

1. **License gate (public repo).** This repo is PUBLIC. A font whose base
   license bars distributing modified versions does **not** go in here.
   **LosAngelesCustom is HELD** — its Canterbury base license (Steffmann /
   1001Fonts EULA) prohibits distributing modified versions without the
   author's written permission. It is not in this repo, must not be added,
   and is named here only so nobody adds it by accident. It stays in the
   league project repo until the owner gets written permission or rules
   otherwise.
2. **Binaries go by the owner's own git push.** The connector flow used
   for repo work here pushes text only. Font binaries (TTF/WOFF/WOFF2,
   zips, video) still need the owner's own git-client push — they are
   queue item Q1 in `WORK_QUEUE.md`, not something an agent works around.
3. **No credentials, ever.** No passwords, tokens, API keys, or secrets in
   any file, commit, or PR — in this repo or in a sync record. Run a
   secret scan (gitleaks, per `AGENTS.md`) before every push.
4. **Anti-clobber / no-data-loss.** Read your deletions before every
   commit; unexplained deletions are a hard stop. The no-deletion-guard
   CI enforces this on every PR. Full text: `AGENTS.md` and
   `docs/NO-DATA-LOSS-RULES.md`.
5. **A family counts only when it is complete:** built by the pipeline,
   stored in `fonts/<family>/`, with TTF + specimen + PNG pack, and its
   source and license written down next to it in its README.

## How work flows

Queue (`WORK_QUEUE.md`) → claim on the board (`BOARD.md`) → build on a
short-lived branch (`PIPELINES.md` + `TOOLCHAIN.md`) → PR → checks green,
deletion guard clean → merge → close the claim, update `HANDOFF.md` in
the same PR when state changed. The full agent version is
`AGENT_WORKFLOW.md`.
