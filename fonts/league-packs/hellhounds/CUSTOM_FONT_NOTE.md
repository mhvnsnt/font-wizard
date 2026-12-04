# LosAngelesCustom v1 — Custom Font Note

**File:** `fonts/hellhounds/LosAngelesCustom.ttf`
**Specimen:** `concept_art/losangeles_custom_specimen.png`
**Built:** 2026-12-03, per the boss's directive — draw the rest of the letters for the
HellHounds Los Angeles pack using the cut letters from the art itself as the style model.

## What this font is

A full working font (A–Z, a–z, 0–9, plus Canterbury's punctuation and accented letters)
built on **Canterbury** (Dieter Steffmann — the closest-matching real font, same classic
Old English model as the jersey lettering), with the 8 letters that actually exist in the
art **replaced by the real hand-traced letters** cut out of
`logos/hellhounds_losangeles_wordmark_alpha.png` — the authentic Mister Cartoon hand
lettering from the Clippers-style master jersey.

## AUTHENTIC glyphs — traced from the art itself (8)

| Glyph | Where it came from in the wordmark |
|---|---|
| **L** | Capital L of "Los" (split from the n it touches in the stacked art) |
| **A** | Capital A of "Angeles," with its long sweeping leg (hangs ~205 units below the baseline, like the art) |
| **o** | The o of "Los" |
| **s** | The s of "Los," with its bottom swash tail |
| **n** | The n of "Angeles" (split from the L it touches in the stacked art) |
| **g** | The g of "Angeles," including its hanging descender curl **and** the curl's detached tip, which was a separate piece in the alpha cut and was put back in its exact position |
| **e** | The first e of "Angeles" |
| **l** | The l of "Angeles" (split out of the merged "les" cluster at the end of the word) |

How they were made: each letter was segmented out of the alpha art (connected-component
analysis; the two places where letters touch in the stacked wordmark — L/n and the
l-e-s cluster — were split at the narrowest bridge), upscaled 6×, traced to vector
outlines with **potrace**, converted from cubic to TrueType quadratic outlines with
fontTools (Cu2QuPen), and scaled/baseline-matched to Canterbury's metrics — capitals to
Canterbury's cap height, small letters to its x-height, the l to its ascender height —
with Canterbury's own side bearings (so authentic and derivative letters space the same
way and sit on the same baseline). Contour directions were corrected so all counters
(the holes in o, e, g, A, n) render hollow.

## DERIVATIVE glyphs — style-matched, not from the art (everything else)

All remaining glyphs (the other 18 capitals, 18 lowercase, digits, punctuation, accents)
are **Canterbury's own letters, narrowed 7% horizontally** (outlines and advance widths)
to push them toward the art's taller, narrower proportions, so they sit comfortably next
to the authentic 8. Accented letters that Canterbury builds from a base letter (é and
similar) automatically inherit the authentic base letter where one exists.

**Plain-words limits — what was NOT done:**
- The derivative letters keep Canterbury's own terminals and details. Nobody hand-drew
  new spiked terminals or swashes onto them; the only programmatic change is the 7%
  narrowing. They are close family, not the real hand.
- The art's arch (the wordmark's stacked, curved layout) is a property of the logo art,
  not the font. Set in this font, words run straight on one baseline — that's what a
  font is for. The logo itself keeps using the original alpha art.
- The source art is small (472×340 px), so the authentic outlines carry a little of the
  original bitmap's roughness, smoothed by the trace. At jersey/wordmark sizes this reads
  as hand texture; at billboard sizes it would want a manual cleanup pass.

## Verification

fontTools reload check: family name "LosAngelesCustom," full character set A–Z a–z 0–9
present, 236 glyphs total (same as Canterbury), counters probed hollow. Specimen sheet
shows the full alphabet, digits, "Los Angeles," and the mixed line "HellHounds
Wrestling" with authentic letters in bright bone and derivatives dimmed.

## License note — read this

- **Canterbury base:** © Dieter Steffmann, under the 1001Fonts Free For Commercial Use
  license filed next to this note (`1001fonts-canterbury-eula.txt`). That license
  allows free personal and commercial **use**, but §3 says Canterbury "may not be
  modified, altered, adapted or built upon without written permission by its respective
  author," and §4 restricts distribution. **LosAngelesCustom is therefore an internal
  project file**: fine to use inside this project's builds and artwork, but do NOT
  sell it, publish it, or hand it out as a font unless written permission is obtained
  from the author. The unmodified Canterbury.ttf in this folder is untouched and
  covered by its own license as downloaded.
- **Authentic glyphs:** traced from the project's own wordmark art
  (`hellhounds_losangeles_wordmark_alpha.png`) — the lettering itself is Mister
  Cartoon's hand-rendered design made for the Clippers City Edition jersey, which the
  project already treats as reference/logo art. The tracing, font engineering, and the
  style-matching work are our own.

---

# LosAngelesCustom v2 — the hand-drawn pass

**File:** `fonts/hellhounds/LosAngelesCustom_v2.ttf` (v1 stays saved as-is, untouched)
**Specimen:** `concept_art/losangeles_custom_v2_specimen.png` — full alphabet, digits,
"Los Angeles," enlarged details, and "Wrestling" set in v1 vs v2. On the specimen,
bright bone = authentic, **gold = drawn for v2**, grey = untouched derivative.
**Built:** 2026-12-03, per the boss's directive — v1 is version one; this is version
two, with the spikes and flourishes hand-drawn onto the derivative letters at the
vector level (fontTools outline editing), using the 8 authentic glyphs as the style
templates. The 8 authentic glyphs are byte-identical to v1 (verified by outline
hash) — nothing about the real hand was touched. Metrics and spacing are unchanged.

## What was drawn, glyph by glyph (19 glyphs changed)

**Spiked terminals — 12 capitals: B, D, E, F, H, I, P, T, U, V, W, Y.**
The authentic L and A end their head strokes in sharp spike points. Each of these
derivative capitals got a matching drawn spike finial at the top of its main stem —
a sharp point leaning slightly left, seated into the stem top so it grows out of the
stroke instead of sitting on it. E and F carry their stems in the center (their left
sides are drawn bowls/sweeps), so their spikes are anchored on the stem where it
meets the top bar. The spikes are deliberately modest — terminal points, not horns —
so the letters stay legible and in family with the authentic ones.

**Descender curls — 4 letters: p, q, y, j.**
The authentic g's signature is its deep hanging curl (it dives to −309 units, more
than twice as deep as Canterbury's descenders, bends left as it drops, and finishes
in a separate curl tip). These four letters' descenders were redrawn in that spirit:
deepened (to about −205), bent progressively left as they descend, and finished with
a drawn spiral curl tip modeled on the g's curl proportions — including the echo of
the g's detached tip, which sits as its own small piece at the foot of the curl.

**Sweeping legs — 3 capitals: R, K, X.**
The authentic A's long leg sweeps down past the baseline and hooks. The R and K got
a drawn tapered sweep continuing off the foot of their legs — running down, then
curling back left under the letter, ending in a point. The X got the same treatment
off its lower-left arm. Each sweep is a single drawn tapered sliver, widest where it
leaves the leg and sharpening to the tip.

## Left alone on purpose (named)

- **M and N** — their stem tops already end in drawn points and flourishes in the
  base design; adding a spike would double the terminal and muddy them.
- **C, G, O, Q, S** — round letters: their tops are curves, not stem ends, so a stem
  spike has nowhere honest to sit. **J** already ends in a drawn hook, and **Z**'s
  top is a diagonal bar with no stem end.
- Everything else (the remaining lowercase, digits, punctuation, accents) is
  unchanged from v1 — the drawing pass covered the capitals' head terminals, the
  four descenders, and the three leg sweeps the boss named.

## Verification

fontTools reload check on the v2 file: family "LosAngelesCustom," version string
"Version 2.000," full character set A–Z a–z 0–9 present, 236 glyphs (same as v1).
Outline-hash comparison v1→v2 confirms **exactly** the 19 glyphs above changed, the
8 authentic glyphs and all digits are identical, and no other glyph moved.

## License note

Same as v1, unchanged: LosAngelesCustom v2 is built on Canterbury and is an
**internal project file** — fine inside this project's builds and artwork, but do
NOT sell it, publish it, or hand it out as a font unless written permission is
obtained from Canterbury's author (see the v1 license note above). The drawn v2
additions are our own work; the restriction comes from the base font's license.
