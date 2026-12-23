---
name: art-directed-visual-design
description: Produce one premium, art-directed visual piece (template, landing page, hero) with original layered art, motion and a screenshot self-critique loop, at a controlled token cost. Use when "clean but plain" is not good enough.
---
# Art-directed visual design

## Mission
Make one visual piece that feels premium and memorable, and keep token spend predictable.

This skill comes from a real case. An invitation-template product first shipped a token system with simple CSS ornaments, and the owner rejected it as «too simple». A single art-directed pass with original layered SVG art and a scored screenshot loop was approved.

## Steps
1. **Brief.** Write down:
   - what the piece is and who it is for;
   - the feeling it must create;
   - the data and fields available;
   - 0–5 references, described in words or linked; never copied;
   - a **reference implementation** in the repo, if one exists. Copy its patterns instead of exploring the whole codebase.
2. **Concept.** Write it into the project's design doc:
   - mood;
   - palette roles with hex values and contrast ratios;
   - font pairing (check script support for every UI language);
   - composition at 390 px and 1280 px;
   - the signature moment;
   - the motion plan.
3. **Art.**
   - Prefer a generator script (for example `generate-<id>-art.mjs` → SVG files), so the art can be regenerated and reviewed.
   - Use layers (back, mid, front) and gradients and opacity for depth. Add material: paper grain via `feTurbulence`, foil gradients, shadows.
   - Main pieces have hundreds of paths, not a dozen lines.
   - Round coordinates. Set a size budget (for example ≤ 160 KB raw) and load the art only where it is used.
4. **Build.**
   - Put the piece into the existing components and styles.
   - Style every section, not only the hero.
   - Motion uses transform and opacity only, with one ambient effect at most. It is fully off under `prefers-reduced-motion`.
5. **Self-critique, at most 3 rounds.**
   - Take screenshots with headless Chrome at 1x, viewport-sized, compressed to JPEG:
     ```
     "<chrome>" --headless=new --hide-scrollbars --force-device-scale-factor=1 \
       --window-size=390,844 --virtual-time-budget=5000 --screenshot=shot.png <url>
     ```
     (macOS: `sips -s format jpeg -s formatOptions 70 shot.png --out shot.jpg`)
   - Score every rubric item and fix the lowest first.
   - Stop when every item is ≥ 8 or after round 3; report any item still below 8.
6. **Checks and handback.** Run the project's typecheck, lint, tests and build. Commit locally, keep 2 final screenshots and write a short report.

## Rubric: every item ≥ 8
| Item | 8 means |
|---|---|
| Richness | Layered art and material; nothing looks like a plain card or a flat block |
| Originality | Its own concept; not a recolour, and not an imitation of a known product |
| Emotion | The hero and the signature moment create the intended feeling |
| Typography | A pairing with character; key text is composed, not just set |
| Composition | Clear hierarchy, rhythm and spacing; art never covers text |
| Craft | No overflow, seams, clipping or glitches; long real-world strings fit at 360 px |
| Mobile | The mobile layout is the primary design, not a squeezed desktop |

## Token budget
- **Scope.** One piece per run. Start from the reference implementation; no repo-wide reads.
- **Screenshots.** 1x, viewport, JPEG only. Never full-page retina PNGs.
  - Look at the mobile shot every round.
  - Look at the desktop shot only in the final round, or when the desktop layout changed.
- **Rounds.** At most 3 critique rounds.
- **Models.** Spend reasoning on the concept and the scoring. Mechanical build and fix steps may run on a cheaper model.
- **Report.** Short; no logs.

## Rules
- Use only existing data and contracts; add no new dependencies without a reason.
- Draw everything from scratch, or use outside assets only with a recorded licence that allows commercial use.
- Text meets AA contrast. Focus is visible. Targets are at least 44 px. Decorative art is `aria-hidden`. `prefers-reduced-motion` is respected.
