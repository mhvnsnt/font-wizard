# PIPELINES.md — how a font goes from artwork to shipped pack

Every pipeline here names its real script in `pipeline/` or `api/`.
The original, fuller doc is `docs/FONT-PACK-PIPELINE.md`; this file is
the workshop map of all the pipelines, including the repo pipelines
(git, verification, release) that the original doc does not cover.

## 1. Build pipeline — artwork → family (the foundry line)

From `README.md` / `docs/FONT-PACK-PIPELINE.md`, as the code stands:

1. **Extract** — `pipeline/extract_glyphs.py --src card.png --grid 9 4
   --chars "ABC..." --out work/<family>/glyphs/`
2. **Generate missing glyphs in-style** — per the family build scripts
   (`pipeline/build_tdw.py` is the Trippy Drippy Wizard example).
3. **Vectorize** — `pipeline/vectorize.py --glyphs work/<family>/glyphs/
   --out-svg work/<family>/svg/` (pypotrace; system `potrace` required).
4. **Assemble** — `pipeline/build_ttf.py --glyphs ... --name MyFamily
   --out fonts/<family>/MyFamily-Regular.ttf`
   (`pipeline/build_font.py` is the other assembly entry point.)
5. **Export PNG pack** — `pipeline/export_png.py --glyphs ... --out
   fonts/<family>/png/` (transparent glyph PNGs for designers).
6. **Specimen** — `pipeline/render_specimen.py --ttf
   fonts/<family>/<Family>-Regular.ttf --out fonts/<family>/SPECIMEN.png
   --title "My Family"`.
7. **Family README** — source, license, build command, status, written
   next to the font. A family is not done without it (see the gate in
   `WORKSHOP.md`).

Working files live under `work/<family>/` during a build; only finished
product lands in `fonts/<family>/`.

## 2. Federation pipeline — pull a free font in as base/reference

1. `python api/federate.py "Space Grotesk"` — resolves the family through
   `api/google_fonts.py` / `api/fontsource.py` and drops it into the
   pipeline as a base or reference.
2. **License is recorded at pull time**, in the target family's README —
   name, source, license, date. An open license that permits modification
   and distribution is what makes a base usable in this PUBLIC repo.
   If the license bars distributing modified versions, the font does not
   enter this repo — that is the gate that holds LosAngelesCustom out.

## 3. Commercial / promo pipeline

`pipeline/make_commercial.py` + `pipeline/commercial_rotation.json`
build the font commercial videos that ship inside family folders
(Bush and Block Burner carry theirs). Video work follows the shared
animation playbook named in `README.md` — reference it, do not copy it
into this repo. The art-stack helpers (`tools/art-stack/`: background
removal, inpaint, composite, video shortcuts) are documented in
`TOOLS.md`.

## 4. Verification pipeline — what "checked" means before merge

Today (be honest): a PR is checked by the no-deletion guard CI and by
the merging agent's own read of the diff. There is **no automated font
QA yet** — that gap is queue item Q3. Until Q3 lands, the manual
minimum for any PR touching fonts or pipeline code is:

- The changed TTF loads with fontTools and reports a sane name table
  and glyph count (run it, paste the output in the PR).
- The specimen for a changed family was re-rendered and **looked at**.
- The deletion list was read (anti-clobber) and the secret scan ran
  (gitleaks) — both named in the PR body.
- New paths were checked against the license gate before the PR opened,
  not after.

## 5. Git pipeline — how changes land

Short-lived branch off current `main` → PR → no-deletion guard green +
manual verification above → merge commit (never squash/rebase/force —
see `AGENTS.md`) → claim closed on `BOARD.md`, `HANDOFF.md` updated in
the same PR when state changed. This is the flow PRs #13–#21 actually
used; direct pushes to `main` are not the flow, even when a tool
allows them.

**Binary rule:** this pipeline carries text through the connector.
Font binaries, zips, and videos land only by the owner's own git push
(queue Q1) or a full local clone push by whoever holds one — never by
splitting, encoding, or re-hosting tricks.

## 6. Release pipeline — target state (not yet live)

No releases or tags exist yet (queue Q5). The agreed shape when it
starts: family version in its README → manifest regenerated (Q4) →
tag `vX.Y.Z` on main → GitHub Release with per-family zips → release
recorded in `HANDOFF.md`. Until Q5 is worked, "shipped" means "merged
to main", and nothing here claims otherwise.
