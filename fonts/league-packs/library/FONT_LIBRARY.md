# FONT LIBRARY — the deep bench

Built 2026-12-03 as the reserve shelf behind the team packs in
`fonts/` (see `fonts/FONT_PACK.md` for the 12 teams' working fonts).
Five categories: `gta/`, `clones/`, `display/`, `text/`, and
`flavor/` — the flavor shelf (§5) was added 2026-12-03 after the boss
called the first cut "boring": it's the character bench, all display
faces with a strong theme. Extras and reserves live here on purpose —
future teams, posters, menus, and one-off graphics pull from this
shelf instead of hunting fonts again.

**Every pulled file was verified with fontTools** (opens as a real
font, internal family name matches the label). 106 font files,
72 families, 0 bad.

**Licenses:** everything from Google Fonts is **SIL Open Font License
1.1 (OFL)** — free for commercial use, jerseys, menus, and the game.
The dafont pulls carry their makers' own terms, recorded per font
below (Pricedown's EULA is filed in `gta/`, Norse's license in
`flavor/`). Commercial faces with no legit free version are listed
as NOT PULLED with the reason — no pirated font files, ever.

---

## 1. GTA PACK — `gta/` (4 families, 7 files + EULA)

| Font | Files | Matches / for | Source | License | Status |
|---|---|---|---|---|---|
| **Pricedown** (Ray Larabie / Typodermic) | `Pricedown.otf` | **THE GTA logo typeface** — the series wordmark from GTA III through GTA V, and the ancestor of the league's whole look | Typodermic's free download via dafont (maker's own channel) | Typodermic Desktop EULA 2026 (filed: `typodermic-desktop-eula-2026.pdf`) — free for commercial use; don't publicly redistribute the font file itself | ✅ PULLED |
| **Diploma** (Vladimir Nikolic) | `Diploma.otf`, `Diploma-Outline.ttf` | **GTA San Andreas** subtitle lettering — the gothic/Old English hand under the SA logo (the commercial original is a Diploma-class blackletter) | Maker's dafont page, listed "100% Free", author note "free!" (no separate license file in the package — maker's listing declaration is what's on record) | Free per maker's dafont listing | ✅ PULLED |
| **Yellowtail** | `Yellowtail-Regular.ttf` | **Vice City stand-in** — free 80s brush script in the family of the VC logo script (the real VC script traces to Rage Italic, below) | Google Fonts | SIL OFL 1.1 | ✅ PULLED |
| **Signika** (×3 weights) | `Signika-Regular/SemiBold/Bold.ttf` | **GTA V stand-in** — rounded humanist sans in the class of Chalet, GTA V's UI typeface (below) | Google Fonts | SIL OFL 1.1 | ✅ PULLED |
| Rage Italic (Letraset/Monotype) | — | The actual typeface family behind the Vice City logo script | — | Commercial — no legit free release | ❌ NOT PULLED — Yellowtail is the free stand-in |
| Chalet (House Industries) | — | GTA V's actual UI typeface (menus, HUD, signage) | — | Commercial — House Industries license only | ❌ NOT PULLED — Signika is the free stand-in |
| Sign Painter (House Industries) | — | Basis for GTA V's casual script lettering (storefronts, tattoos) | — | Commercial | ❌ NOT PULLED — closest free script already in the team packs is Pacifico (`fonts/jersey/`) |

---

## 2. INDUSTRY CLONES — `clones/` (10 families, 21 files)

Famous commercial faces → their legitimate free lookalikes. All
Google Fonts, all SIL OFL 1.1, all ✅ PULLED.

| Font | Files | Free lookalike for | Notes |
|---|---|---|---|
| **Inter** | Regular, SemiBold, Bold | Helvetica / modern neo-grotesque class | The current industry-standard UI sans; sharper than Helvetica, built for screens |
| **Arimo** | Regular, Bold | **Arial / Helvetica — metric-compatible** | Croscore family (same project as Liberation Sans/Tinos/Cousine): swap for Arial/Helvetica with identical line breaks |
| **Jost** | Regular, Medium, SemiBold | **Futura** | Geometric sans, near-exact Futura revival (indestructible type* lineage) |
| **Tinos** | Regular, Bold | **Times New Roman — metric-compatible** | Croscore Times twin |
| **Cousine** | Regular, Bold | **Courier New — metric-compatible** | Croscore mono twin |
| **Gelasio** | Regular, Bold | **Georgia — metric-compatible** | Croscore Georgia twin, book/UI serif |
| **EB Garamond** | Regular, Medium, SemiBold | **Garamond** | Classic old-style serif for print/editorial looks |
| **Anton** | Regular | **Impact — condensed heavy class** | The headline/meme-weight condensed; poster and jersey-number energy |
| **Cinzel** | Regular, Bold | **Trajan** | Carved Roman capitals; also a working team font (Salem numbers, `fonts/salem/`) — library copy keeps the shelf self-contained |
| **Bree Serif** | Regular | Cooper Black–class soft serif (neighbor, not a clone) | Rounded, friendly heavy serif — the shelf's stand-in for 70s soft-display work |
| Cooper Black (URW/Bitstream) | — | — | ❌ NOT PULLED — commercial, and no legit free clone exists; Bree Serif covers the soft-serif slot approximately |

---

## 3. SPORTS & DISPLAY EXTRAS — `display/` (20 families, 23 files)

All Google Fonts, all SIL OFL 1.1, all ✅ PULLED.

| Font | Files | For |
|---|---|---|
| **Graduate** | Regular | Varsity / college block — jerseys, pennants, draft graphics |
| **Alfa Slab One** | Regular | Heavyweight slab — sports posters, "big game" headlines |
| **Bebas Neue** | Regular | Tall condensed sports display staple (also DOA's team font) |
| **Barlow Condensed** | Medium, SemiBold, Bold | Modern sports-broadcast UI — scorebugs, lower thirds |
| **Rye** | Regular | Western / circus wood-type — rodeo and throwback posters |
| **Creepster** | Regular | Horror display — Salem/HellHounds Halloween material |
| **Press Start 2P** | Regular | Retro-arcade pixel — Fighting team menus, Easter eggs |
| **Monoton** | Regular | Neon marquee / Vegas tubes — Jersey boardwalk nights |
| **Limelight** | Regular | Art-deco marquee — casino/Vegas, vintage event posters |
| **Racing Sans One** | Regular | Racing italic display — motorsport crossovers |
| **Faster One** | Regular | Speed-striped italic — racing/track graphics |
| **Audiowide** | Regular | Tech/racing wide sans — futuristic team concepts |
| **Saira Stencil One** | Regular | Military stencil — RE team extras, crate/gear markings |
| **Rubik Spray Paint** | Regular | Graffiti spray — street-league posters, wall art |
| **Permanent Marker** | Regular | Hand marker — whiteboard plays, signatures, notes |
| **UnifrakturCook** | Bold | Tattoo blackletter extra — heavier than the Cutters' UnifrakturMaguntia |
| **New Rocker** | Regular | Blackletter-metal — HellHounds extras, concert-style posters |
| **Keania One** | Regular | Heavy metal display — the shelf's "chrome" face (true chrome is a render effect; see the HellHounds diamond-chrome wordmark) |
| **Bangers** | Regular | Comic display — POW/BAM graphics, kids'-show throwbacks |
| **Comic Neue** | Regular, Bold | Comic Sans–class casual hand sans, cleaned up — the legit free answer to Comic Sans |

---

## 4. TEXT WORKHORSES — `text/` (8 families, 24 files)

The UI families a full game needs. All Google Fonts, all SIL OFL 1.1,
all ✅ PULLED.

| Font | Files | Role |
|---|---|---|
| **Roboto** | Regular, Medium, Bold | Android/system UI standard — default game UI candidate |
| **Roboto Condensed** | Regular, Bold | Dense menus, roster tables |
| **Roboto Mono** | Regular, Medium, Bold | The mono — stats readouts, debug, code-style numbers |
| **Montserrat** | Regular, SemiBold, Bold, ExtraBold | Geometric sans — Carolina's family (ExtraBold is her wordmark weight in the team pack); full weight run here |
| **Open Sans** | Regular, SemiBold, Bold | Neutral humanist UI/body text |
| **Source Sans 3** | Regular, SemiBold, Bold | Adobe's open UI sans — clean long-text workhorse |
| **Archivo** | Regular, SemiBold, Bold | Grotesque in the Helvetica Now class — A-Team's family (Archivo Black is the wordmark cut in the team pack) |
| **Oswald** | Regular, Medium, SemiBold | Condensed headline workhorse — number font for four teams in the packs; library weights for general use |

---

## 5. FLAVOR SHELF — `flavor/` (30 families, 31 files)

The character bench — distinctive themed display faces for future
teams, event posters, and one-off graphics. Everything is Google
Fonts / SIL OFL 1.1 except Norse (maker's own free license, filed
beside it). All ✅ PULLED and fontTools-verified. Specimen sheet:
`concept_art/font_library_flavor.png`.

| Font | Files | Flavor | Source | License |
|---|---|---|---|---|
| **Berkshire Swash** | Regular | Tattoo script — LA-hand class: heavy swash script, tattoo-flash weight | Google Fonts | SIL OFL 1.1 |
| **Bungee Shade** | Regular | Wildstyle graffiti — layered 3D block shade (Rubik Spray Paint on the display shelf is the spray-can mate) | Google Fonts | SIL OFL 1.1 |
| **Luckiest Guy** | Regular | Bubble graffiti — fat rounded bubble letters | Google Fonts | SIL OFL 1.1 |
| **Tilt Neon** | Regular (variable) | Chrome / 80s-neon retro, Outrun class — neon-tube letterforms (true chrome is a render effect; Monoton is the marquee mate) | Google Fonts | SIL OFL 1.1 |
| **Poiret One** | Regular | Art deco / Gatsby — hairline geometric deco (Limelight is the deco-marquee mate) | Google Fonts | SIL OFL 1.1 |
| **Ewert** | Regular | Circus / carnival — ornamented poster Tuscan | Google Fonts | SIL OFL 1.1 |
| **Smokum** | Regular | Western rodeo / wanted — wood-type slab (Rye is the shelf mate) | Google Fonts | SIL OFL 1.1 |
| **Nosifer** | Regular | Horror — dripping blood display | Google Fonts | SIL OFL 1.1 |
| **Eater** | Regular | Horror — gothic scratch horror (Creepster is the shelf mate) | Google Fonts | SIL OFL 1.1 |
| **Norse** (Joël Carrouché / JCfonts) | Regular, Bold (.otf) | Viking / Norse — rune-cut Latin capitals | Maker's dafont listing, "100% Free" — author note: "100% free for personal and commercial use" | Joël Carrouché Free Font License v1.2 (filed: `Norse-freefont-license.txt`) — free for graphics/logos/artwork, personal + commercial; no modifying or redistributing the font file |
| **Pirata One** | Regular | Pirate / nautical — blackletter with sea-dog swagger | Google Fonts | SIL OFL 1.1 |
| **Marcellus** | Regular | Mafia / mob serif — flared Roman capitals in the Godfather-poster (Trajan) class | Google Fonts | SIL OFL 1.1 |
| **Fugaz One** | Regular | Hot-rod / racing — slanted speed lettering | Google Fonts | SIL OFL 1.1 |
| **Shrikhand** | Regular | Psychedelic 60s — chunky retro poster curves | Google Fonts | SIL OFL 1.1 |
| **Rubik Burned** | Regular | Punk / grunge distressed — burned-out Rubik | Google Fonts | SIL OFL 1.1 |
| **Playfair Display** | Regular (variable) | High-fashion Didone — the Vogue-class editorial serif | Google Fonts | SIL OFL 1.1 |
| **Bodoni Moda** | Regular (variable) | High-fashion Didone — a true Bodoni revival, Playfair's mate | Google Fonts | SIL OFL 1.1 |
| **Orbitron** | Regular (variable) | Esports / angular gaming — squared futuristic caps | Google Fonts | SIL OFL 1.1 |
| **Syncopate** | Regular | Y2K techno — wide-tracked techno caps | Google Fonts | SIL OFL 1.1 |
| **Trade Winds** | Regular | Tiki / tropical — casual island display | Google Fonts | SIL OFL 1.1 |
| **Rakkas** | Regular | Egyptian display — inscription-flavored display serif; the closest legit free face for pharaoh-era graphics | Google Fonts | SIL OFL 1.1 |
| **Russo One** | Regular | Russian constructivist — blunt Cyrillic-born poster sans | Google Fonts | SIL OFL 1.1 |
| **Grenze Gotisch** | Regular (variable) | Blackletter extra — full weight-range textura beyond the shelf's Cook/New Rocker cuts | Google Fonts | SIL OFL 1.1 |
| **Germania One** | Regular | Blackletter extra — sharp Germanic display blackletter | Google Fonts | SIL OFL 1.1 |
| **Bevan** | Regular | Varsity with flair — heavy Clarendon slab with poster swagger (Graduate is the plain varsity mate) | Google Fonts | SIL OFL 1.1 |
| **Mochiy Pop One** | Regular | Comic / manga display — Japanese pop poster lettering with full Latin | Google Fonts | SIL OFL 1.1 |
| **Uncial Antiqua** | Regular | Medieval / fantasy — Celtic uncial hand | Google Fonts | SIL OFL 1.1 |
| **Metamorphous** | Regular | Medieval / fantasy — carved manuscript display | Google Fonts | SIL OFL 1.1 |
| **Lobster** | Regular | Baseball script — the ballpark class: bold connected script (Yellowtail in the GTA pack is the brushier mate) | Google Fonts | SIL OFL 1.1 |
| **Fascinate Inline** | Regular | Casino / slot display — chunky inline signage | Google Fonts | SIL OFL 1.1 |

---

## Totals

| Category | Families | Font files | Status |
|---|---|---|---|
| GTA pack | 4 | 7 (+ Typodermic EULA PDF) | all pulled |
| Industry clones | 10 | 21 | all pulled |
| Sports & display extras | 20 | 23 | all pulled |
| Text workhorses | 8 | 24 | all pulled |
| Flavor shelf | 30 | 31 (+ Norse license TXT) | all pulled |
| **Library total** | **72** | **106** | **0 verification failures** |

NOT PULLED (commercial, no legit free release): Rage Italic,
Chalet, Sign Painter, Cooper Black — each with its free stand-in
pulled and noted above.
