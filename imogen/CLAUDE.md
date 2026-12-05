# Imogen — Claude Context

## What This Is
The Imogen suite: a collection of labs, experiments, and finished mini-projects. Distinct from the main D&D site — different aesthetic, different purpose.

## Aesthetic: Clinical, Sterile, Gallery
Imogen is **the art gallery**. Think museum wall text, curator's office, white-cube exhibition space. Not the fantasy parchment of the D&D site, not the homemade warmth of other sections.

Design language:
- **Font:** `Inter` (clean, neutral humanist sans). Never Almendra, Cinzel, or anything decorative.
- **Palette:** soft light backgrounds (`#FAFAFA`, `#F5F5F5`), dark slate text (`#2F4F4F`), white card containers.
- **Restraint:** subtle shadows, fine borders (`#E8E8E8`), generous whitespace. No decorative flourishes, no patterned backgrounds, no color blocking for its own sake.
- **Sticky top nav** with centered links — institutional, not playful.
- **Tone of copy:** neutral, observational. Titles state what something is. No exclamation points.

If a design choice would look at home in a high-end portfolio or a contemporary art museum's website, it fits Imogen. If it would look at home on a D&D wiki or a late-90s GeoCities page, it does not.

## The Exception: Apocrypha
**`apocrypha/` is an art piece inside the gallery and has its own rules.** It intentionally breaks the clinical aesthetic in service of its own horror-archive fiction: Cyrillic, amber terminals, glitch overlays, degradation filters, no favicon, ambient audio. See `apocrypha/CLAUDE.md` for its instructions. Do not apply the gallery aesthetic to Apocrypha, and do not apply Apocrypha's aesthetic to anything else in Imogen.

## File Map
| File | Purpose |
|------|---------|
| `index.html` | Imogen hub — links to all projects |
| `chonkinvaders.html` | Chonk Invaders mini-game (Space Invaders variant with cats) |
| `rastamanjan.html` | Music player page with scrolling titles + album download |
| `lab1.html`–`lab4.html` | Numbered lab experiments |
| `lab5-backup.html` | Backup/older version of a lab — scratch file |
| `staging-1.html` | "Signal.01: Iterative Memetics Sandbox" — staging experiment |
| `staging-2.html` | Lab staging page — scratch file |
| `password-protection-component.html` | Reusable password gate component |
| `apocrypha/` | Apocrypha sub-project — its own aesthetic (see `apocrypha/CLAUDE.md`) |
| `catgame/` | Assets for Chonk Invaders |
| `keulsepotten/` | **Keulse potten** (2026-12-05): 3D brick breaker in three.js (self-hosted `three.module.min.js` r170 + licence, loaded via importmap, no CDN). Joe's father (`vader.png`, face cut from Joe's photo) is a bobblehead paddle throwing cockatiels at 55 grey/cobalt salt-glazed stoneware pots (five lathe shapes, six canvas-drawn glazes); his mother (`moeder.png`) runs behind the pots dropping power-ups (flock, big catcher, fireball, extra life, slow motion). Three 55-pot layouts (grid, pyramid, staggered) cycle with rising speed. A tabby kitten (`kat.png`, Joe's cat) slips in over a side rail every ~15-30 s, stalks a cockatiel on the open floor (never among the pots), pounces and carries it off; no life lost, father gets a fresh bird if it was the last one. **Three-level structure (Joe's plan):** level 1 pots (played once), level 2 'Blue' (house painting), level 3 'GTA Oldebroek' (racing game), then a finale with cumulative score + best in localStorage `kp-best`. **Level 2** lives in the `H` object (own scene/camera; `mode` = 'pots' | 'paint'): cut-away dollhouse, 5 rooms, ~50 furniture items + wall pieces (each lerps original colour → one of `BLUES`), floors are canvas textures painted by the roller trail (count as done at 93% of *reachable* cells, computed by flood fill in `floorNeeds()`). Paint runs out (tins in hall + living room), father wanders a room graph (`NODES`/`EDGES`) and blocks doorways; bumping him spills paint and turns his cardigan bluer. Clock 2:30: a pathfinding autopilot finishes in 95-134 s. **Level 3** lives in `G` (`mode` = 'drive'): Vice City palette (pink/teal neon, purple-orange sunset, Arial Black italic HUD; evokes GTA, no Rockstar logo or font). Father drives a black Golf **cabriolet** (roof down so both bobbleheads face the chase camera; Joe asked for a black VW, Golf, dad driving). 790 m street: fields + cows, village between `VILLAGE_IN`/`VILLAGE_OUT` (procedural Dutch brick houses, shops with neon signs, church with spire, crossing with side road), limit 50 with two flitspalen (speed cameras). Hazards (Joe's picks): traffic (tractors that turn off, cyclists, a bus pulling out, oncoming cars), cows crossing through field gates, pedestrians on zebras (they leap clear, never hit), police (stars; a car per two stars; contact = BUSTED, -8 s). Clock 75 s: speeding autopilot finishes with ~15 s left, a law-abiding one runs out ~170 m short. Touch pedals on coarse pointers. Sounds synthesised. Linked from the gallery `index.html` (2026-12-05). |
| `resources/` | Imogen-specific images/assets |

## Notes
- All internal links in `imogen/` use relative paths — keep them that way.
- `lab5-backup.html` and `staging-*.html` are WIP/scratch files; may not be linked from the hub.
- When adding a new lab, add it to `index.html` too — but only once it's ready to be shown in the gallery.
- Audio files for Apocrypha live at `/resources/` (root), not inside `imogen/`.
