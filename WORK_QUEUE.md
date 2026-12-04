# WORK_QUEUE.md — what is next, in order

The queue is worked top-down. An item moves only when someone claims it
on `BOARD.md`. Done items move to the bottom section with the PR that
closed them — they are not deleted, so the record of what was owed
stays readable.

## Now

### Q1 — League font binaries still need the owner's own git push
The league pack *index* files are on main (PR #21), but the actual font
binaries are not in this repo: the connector route pushes text only.
The binaries are complete in the league project repo. **This item is the
owner's to run** (his own git client, from his PC) — an agent cannot do
it through the connector and must not work around it with another host.
- Held out of this item, and out of the repo entirely: **LosAngelesCustom**
  (license gate — see `WORKSHOP.md`).

### Q2 — Decide open PR #18 (PRE-MADE PARTS FIRST rule)
Opened 2026-11-20, still open. PR #20 later landed the pull-in-first law,
which covers much of the same ground. Decide: merge #18 as-is, refresh
it against current `AGENTS.md`, or close it as superseded with a comment
saying so. Do not leave it open and forgotten — it is also the repo's
only open issue entry.

## Next

### Q3 — Font QA in CI
Today the only workflow is the no-deletion guard. No automated check
touches a font file. Add a PR workflow that, for any changed
`fonts/**/*.ttf` (and pipeline changes), runs fontTools-based checks:
the font loads, name table is sane, glyph count > 0, and a specimen
renders. gftools / FontBakery are the industry tools (see
`INDUSTRY_STANDARD.md`) — start with the light fontTools check, add
FontBakery as a report-only job after. A red check blocks merge the
same day it appears; a permanently red gate is a bug, not background.

### Q4 — Provenance manifest with checksums
Each family README states its source/license, but there is no single
manifest and no checksums. Build `fonts/MANIFEST.md` (or `.json`):
every shipped font file, its family, version, source, license, and
SHA-256. Generate it with a small script in `pipeline/` so it can be
re-run and diffed in CI instead of maintained by hand.

### Q5 — First release: tag and ship a versioned pack
No releases and no tags exist. Once Q3/Q4 land, cut `v0.1.0`: tag main,
publish a GitHub Release with the family zips attached, and record the
release in `HANDOFF.md`. From then on, font changes that ship get a
version bump per family (see `PIPELINES.md`, Release pipeline).

## Later

### Q6 — Branch audit
15 remote branches, several from October/November font WIP. List each
with its last commit and whether its work is merged; the owner decides
which are deleted. **No branch is deleted without the owner's say-so**
(no-data-loss rules).

### Q7 — LosAngelesCustom permission (owner decision, held)
Publishing LosAngelesCustom needs Steffmann's written permission for
the Canterbury base, or the owner ruling otherwise after hearing the
license facts. Until then it stays out of this public repo. Not agent
work — recorded here so it is never "forgotten" into the repo.

### Q8 — ADR starter set
No architecture decision records exist. Start `docs/adr/` with the
decisions already made and living in people's heads: (1) free-tools-only
foundry, (2) text-index-first for league packs with binaries by owner
push, (3) the public-repo license gate. Template in `INDUSTRY_STANDARD.md`.

## Done

| Date | Item | Closed by |
|---|---|---|
| 2026-12-04 | League font-pack index files on main; license gate held LosAngelesCustom; binaries split out to Q1 | PR #21 (merge `cae29a69`) |
| 2026-12-04 | Workshop system docs (this file set) | Workshop PR, branch `workshop-system` |
