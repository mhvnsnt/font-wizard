# TOOLCHAIN.md — the tools, as they actually are in this repo

Everything here is free and open-source — that is a founding rule of
this foundry (`README.md`), not a preference. No paid software, no paid
APIs, no keys. If a step seems to need a paid tool, find the free
industry-standard equivalent first and note it here when it lands.

## Install

```sh
pip install -r requirements.txt
# system package: potrace  (apt install potrace / brew install potrace)
bash tools/art-stack/install.sh   # first time only; creates tools/art-stack/.venv/
```

Python on this stack is the art-stack venv for art tools
(`tools/art-stack/run.sh <script> ...`); the foundry pipeline runs on
the `requirements.txt` environment.

## Core stack (from `requirements.txt`, verified 2026-12-04)

| Tool | Version floor | Used for |
|---|---|---|
| fontTools | >= 4.50 | Read/write/merge TTF/OTF/WOFF/WOFF2, subsetting — the core of `pipeline/build_ttf.py` |
| Pillow | >= 10.0 | Glyph raster work, PNG export, specimen rendering |
| NumPy | >= 1.24 | Array ops for glyph cleanup/recolor |
| pypotrace | >= 0.2 | Bitmap → outline vectorization (needs system libpotrace/potrace) |
| Brotli | >= 1.1 | WOFF2 compression/decompression |
| Requests | >= 2.31 | Google Fonts API, Fontsource CDN federation |

## Documented in the repo, optional/recommended

From `docs/STACKS.md` and `requirements.txt` comments — available to the
pipeline, not required by it:

- **FontForge** (system package) — full font editor + Python scripting.
- **gftools** (pip) — Google Fonts toolchain: QA, fixes, push pipeline.
  The natural base for queue item Q3's FontBakery checks.
- **nanoemoji** (pip) — color font builder (COLRv0/COLRv1, CBDT, sbix).

## Free APIs (no key)

- **Google Fonts API** — `api/google_fonts.py`
- **Fontsource CDN** — `api/fontsource.py`
- **Federation entry point** — `api/federate.py "Family Name"`

Details: `docs/API-GUIDE.md`.

## Art stack (`tools/`, per `TOOLS.md`)

`tools/art-stack/` — shared with the owner's other studio repos:
`bg_remove.py` (u2net / isnet / BiRefNet / rmbg cutouts), `inpaint.py`
(OpenCV, optional LaMa), `vectorize.py` (potrace wrapper), `composite.py`
(text+image cards), `vid.py` (ffmpeg shortcuts). Plus
`tools/fetch/`, `tools/gemini-editor/`, `tools/watermark-removal/`.

## Repo tooling

- **GitHub** — all repo work goes branch → PR → merge through the
  owner's connected GitHub access. The connector route pushes **text
  only**; binaries are the owner's own git push (queue Q1).
- **CI** — GitHub Actions, one workflow today:
  `.github/workflows/no-deletion-guard.yml` (fails PRs that delete files
  without the `approved-deletion` label).
- **gitleaks** — secret scan before every push, per `AGENTS.md`.
  **Credentials are never committed** — no tokens, keys, or passwords
  in files, commits, PR bodies, or sync records.
- **Checksums** — not yet generated for shipped fonts. That gap is
  queue item Q4 (SHA-256 manifest); until it lands, no doc here claims
  checksum verification exists.

## Version honesty

`requirements.txt` pins floors (`>=`), not exact versions, and there is
no lockfile. Builds are therefore not bit-reproducible today. That is
recorded as a gap in `INDUSTRY_STANDARD.md`, not hidden — if a build
ever needs to be reproduced exactly, pin and lock as part of that job
and update this file in the same PR.
