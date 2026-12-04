# INDUSTRY_STANDARD.md — 2026 studio practice vs. this repo, honestly

How a well-run font/software studio works in 2026, mapped line by line
to font-wizard's **verified** state on 2026-12-04 (main head
`cae29a69`, PR #21 merged). Verdicts are Present / Partial / Missing —
a Missing is a queue item, not a shame item, and nothing in this file
claims a practice exists when it does not.

| 2026 practice | What it means | This repo | Verdict |
|---|---|---|---|
| Trunk-based development | One trunk (`main`), short-lived branches, small PRs merged often, no long-lived divergence | All work lands branch → PR → merge on `main` (PRs #13–#21). BUT 15 remote branches exist, some months old, liveness unrecorded | **Partial** — flow is right, branch hygiene is queue Q6 |
| CI checks on every PR | Automated gates run before merge; a red gate blocks and gets fixed the same day | One workflow: `no-deletion-guard.yml`. It is real and it blocks. It is also the *only* check | **Partial** |
| Automated verification of the product | The thing you ship is machine-checked: for fonts, fontTools load/name checks, FontBakery / gftools QA, specimen render diff | No font QA in CI at all. Verification is manual (see `PIPELINES.md` §4 minimum) | **Missing** — queue Q3 |
| Secret scanning | gitleaks / equivalent before push and in CI; no credentials in history | Required by `AGENTS.md` as a manual pre-push step; not a CI job; no credentials are committed (rule held to date) | **Partial** — promote to CI with Q3 |
| Release pipeline | Versioned, tagged releases with built artifacts attached; changelog | No tags, no GitHub Releases, no per-family versions. "Shipped" = merged to main | **Missing** — queue Q5 |
| Provenance & licensing | Every shipped asset traces to a source + license, recorded next to the asset; checksums prove the bytes | Per-family READMEs record source/license — the league pack even ships its base font's EULA text. No checksum manifest. The license gate demonstrably works (LosAngelesCustom held) | **Partial** — checksums are queue Q4 |
| Architecture decision records (ADRs) | Significant decisions written once, in `docs/adr/`, numbered, with context and consequences | No ADRs. Decisions live in `AGENTS.md` laws, `HANDOFF.md`, and PR bodies — findable, but not in decision-record form | **Missing** — queue Q8 |
| Work tracking in the open | A board + queue anyone can read beats chat memory | As of this file set: `BOARD.md` + `WORK_QUEUE.md` + `HANDOFF.md`. Before it, state lived in HANDOFF + PR history only | **Present (new)** — keep it current or it decays to Missing |
| Reproducible builds | Pinned dependencies / lockfile; same input → same font bytes | `requirements.txt` uses `>=` floors, no lockfile. Builds are repeatable in practice, not reproducible in proof | **Missing** — recorded in `TOOLCHAIN.md`; pin when a release (Q5) needs it |
| No-data-loss discipline | Deletion guards, no force-push, backups + SHA-256 before cleanup | Written law (`docs/NO-DATA-LOSS-RULES.md`, anti-clobber in `AGENTS.md`) AND enforced by CI. Born from a real 54k-file wipe in a sister repo | **Present** — the strongest practice in this repo |
| Documentation that matches reality | Docs describe the system as it is; stale docs are treated as bugs | `HANDOFF.md` was stale on arrival of this file set (it predated PR #21). This set was written from a live inventory, and `AGENT_WORKFLOW.md` makes updating HANDOFF part of landing work | **Partial** — process now exists; discipline is on every PR |

## The 2026 font-specific bar

Beyond general software practice, a font foundry in 2026 is expected
to: run FontBakery (or gftools QA) on every family before release;
ship WOFF2 alongside TTF for web use; carry a proper name table with
version strings that match the release tag; and publish specimen +
character-set proof with each family. Font-wizard already does the
specimen/PNG-pack part per family. WOFF2 output, name-table versioning,
and FontBakery are not in the pipeline yet — they belong in Q3/Q5 when
those are worked, and this file gets updated in the same PRs.

## ADR template (for queue Q8)

```markdown
# ADR-NNNN — <decision in one line>
Date: YYYY-MM-DD · Status: accepted
## Context — the facts that forced a choice
## Decision — what was chosen, in plain words
## Consequences — what this makes easy, what it makes hard, what it forbids
```

## Keeping this file true

Any PR that changes a verdict row updates this file in the same PR.
A row that no longer matches the repo is a bug in this file — fix it
like one.
