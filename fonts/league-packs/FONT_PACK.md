# FONT PACK — every team's fonts, on disk

Built 2026-12-03. One folder per team under `fonts/`, holding that team's
wordmark font + number font as real font files (downloaded and verified —
every file opens as a true font with the right family name inside).
Specimen sheet: `concept_art/font_pack_specimen.png` — each team's name
set in its own wordmark font.

**Licenses:** every Google Font here is under the **SIL Open Font License
1.1 (OFL)** — free to use on jerseys, menus, graphics, and in the game,
forever, no fee. The three HellHounds blackletters have their own free
licenses, noted in their section.

---

## The HellHounds city pack — `fonts/hellhounds/`

**The exact match is ART, not a font.** The "Los Angeles" chest lettering
is custom hand lettering by **Mister Cartoon** for the Clippers' 2019–20
Nike City Edition (see FONT_HUNT_CITY.md) — no font can be exact, so the
pack's crown pieces are the lettering itself, cut from the master jersey:

| File | What it is |
|---|---|
| `hellhounds_losangeles_wordmark_alpha.png` | The ORIGINAL lettering, clean alpha cutout — stacked/curved layout + hanging g preserved exactly. **This is the Los Angeles part of the default main logo (boss's ruling, 2026-12-03).** |
| `hellhounds_losangeles_wordmark_diamondchrome_alpha.png` | Same original lettering with the approved diamond-plated chrome silver liquid-metal treatment (version #1, boss-approved "perfect"). |

Typed fallbacks (for menus, name plates, anywhere text gets typed):

| Font | File | License | Note |
|---|---|---|---|
| **Canterbury** (Dieter Steffmann) | `Canterbury.ttf` | 1001Fonts Free For Commercial Use (EULA: `1001fonts-canterbury-eula.txt`) | **Closest typed fallback** — won the font hunt: tall/narrow like the real lettering, sweeping L, A's leg curls below the baseline, g keeps the hanging curve. |
| **Cloister Black** (Dieter Steffmann) | `CloisterBlack.ttf` | Free (Steffmann freeware, personal + commercial) | Runner-up, near-tied with Canterbury; a fraction wider/rounder. The cut on disk is Cloister Black Light. |
| **Chomsky** (Fredrick R. Brennan) | `Chomsky.otf` | SIL OFL 1.1 | Third — the most faithful hanging-curl g of any font tested; lighter, newspaper-masthead feel. Ships as OTF (its official format), kept native rather than converted. |

Team fonts: **Metal Mania** (`MetalMania.ttf`, wordmark — SET by the boss)
+ **Saira Condensed** (`SairaCondensed.ttf`, numbers). Both Google Fonts, OFL.

---

## Team packs (all Google Fonts, all SIL OFL 1.1)

| Team folder | Wordmark font | Number font |
|---|---|---|
| `a-team/` | Archivo Black — `ArchivoBlack.ttf` | Oswald — `Oswald.ttf` |
| `hellhounds/` | Metal Mania — `MetalMania.ttf` (+ city pack above) | Saira Condensed — `SairaCondensed.ttf` |
| `mythics/` | Cinzel Decorative — `CinzelDecorative.ttf` | Saira Condensed — `SairaCondensed.ttf` |
| `carolina/` | Montserrat ExtraBold — `Montserrat-ExtraBold.ttf` | Oswald — `Oswald.ttf` |
| `cutters/` | UnifrakturMaguntia — `UnifrakturMaguntia.ttf` | Oswald — `Oswald.ttf` |
| `portland-goths/` | Special Elite — `SpecialElite.ttf` | Oswald — `Oswald.ttf` |
| `salem/` | Pirata One — `PirataOne.ttf` | Cinzel — `Cinzel.ttf` |
| `jersey/` | Pacifico — `Pacifico.ttf` | Archivo Black — `ArchivoBlack.ttf` |
| `overwatch/` | Rajdhani Bold — `Rajdhani-Bold.ttf` | Rajdhani Bold (same file — one-font system) |
| `doa/` | Bebas Neue — `BebasNeue.ttf` | Bebas Neue (same file) |
| `resident-evil/` | Black Ops One — `BlackOpsOne.ttf` | Share Tech Mono — `ShareTechMono.ttf` |
| `fighting/` | Bungee — `Bungee.ttf` | Archivo Black — `ArchivoBlack.ttf` |

**Totals:** 12 team folders · 25 font files (19 unique fonts: 16 Google
Fonts + Canterbury + Cloister Black + Chomsky) · 2 wordmark art files ·
1 license EULA = 28 files. **Zero failed fetches** — every font in
TEAM_IDENTITY.md is on disk.

Sources: Google Fonts via fonts.googleapis.com (css2 API) for all team
fonts; Canterbury from its official 1001Fonts download; Chomsky from its
official GitHub repo (ctrlcctrlv/chomsky); Cloister Black via cdnfonts
(Steffmann freeware).
