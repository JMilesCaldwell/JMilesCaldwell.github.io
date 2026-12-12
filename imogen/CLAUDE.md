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
| `keulsepotten/` | Two games sharing one folder (faces `vader.png`/`moeder.png`/`kat.png`, self-hosted `three.module.min.js` r170 + licence via importmap, no CDN). **`index.html` = Keulse potten**, the standalone game (2026-12-05, English): 3D brick breaker; Joe's father is a bobblehead paddle throwing cockatiels at 55 grey/cobalt salt-glazed pots (five lathe shapes, six canvas glazes); his mother runs behind the pots dropping power-ups (flock, big catcher, fireball, extra life, slow motion); three 55-pot layouts cycle with rising speed; a tabby kitten (Joe's cat) every ~15-30 s stalks and carries off a cockatiel on the open floor, no life lost. **Keep it standalone: it is merged and Joe wants it untouched.** **`goedhuwelijk.html` = Goed Huwelijk**, the three-level game for the 55th wedding anniversary of Joe's parents **Jaap and Hennie**, all text in **Dutch** (55 pots = 55 years). Level 1 the pots (played once); level 2 'Blauw' in the `H` object (cut-away dollhouse, 5 rooms, ~50 items lerp to `BLUES`, roller-trail floor textures done at 93% of flood-fill-reachable cells via `floorNeeds()`, paint runs out (tins in gang + woonkamer), Jaap wanders a room graph and blocks doorways; clock 2:30, BFS autopilot 95-134 s); level 3 **'GTA Oldebroek'** (name stays) in `G`: Vice City palette (evokes GTA, no Rockstar logo/font), Jaap drives their **new grey cabriolet, no brand named anywhere** (Joe: they just bought a new car; was a black Golf before), roof down so both heads face the chase camera; builder `makeNewCar()` (`makeCar()` is the traffic). 790 m street, fields + cows, village with shops/church/crossing, limit 50, two flitspalen, traffic/cows/zebra pedestrians/police stars, clock 75 s (speeding bot ~15 s left, legal bot ~170 m short). Finale = cumulative score + best in localStorage `kp-best`. Full-screen button bottom-left next to the Imogen link (top-left while driving) plus key F; hidden where the Fullscreen API is missing (iPhone Safari), where home-screen meta tags give a bar-less launch instead. Cards scroll on their own (body is touch-action:none). Both linked from the gallery `index.html` as separate cards. |
| `borobudur/index.html` | **Borobudur** (2026-12-12): three.js scale model in metres (imports `../keulsepotten/three.module.min.js` via importmap; don't move that file). Square platforms in `SQ`, circular terraces in `CIRC`; redented plan from `octant()`/`outline()` (central projection + two steps back = 20 corners). Counts are computed from what is built and shown in the panel (432 niches 104/104/88/72/64, 72 stupas 32/24/16, 504 Buddhas, 100 spouts, foot:body:head 4:6:9). Mudra per side: E bhumisparsa, N abhaya, W dhyana, S varada, 5th balustrade vitarka, stupas dharmacakra. Views: aerial / plan (ortho) / east / terraces / **Walk through** (first person, fullscreen + pointer lock, WASD + mouse, Shift hurries, Esc leaves; touch: drag to look, hold ▲▼; collision = raycast down per probe (radius 0.3 m) against visible meshes, only up-facing faces count as ground (the wedge seams on the diagonals otherwise read as walls and snag the corners), anything above a 0.62 m step is a wall; movement in 8 cm substeps so slow frames can't leap a flight; gates/finials/Buddhas/spouts flagged `noWalk`; balustrade pieces sit flush with the outer faces; pace 1.55 m/s). **Joe's wish (2026-12-12): no descriptive text on the page and no image-upload control.** Panel is controls only; counts live in `window.__boro.counts`. Surfaces: andesite / plaster / **mandala** (three realms removed from the panel 2026-12-12, materials still built). No relief motifs (Joe: if they don't tell the story they add nothing); walls are plain coursed blocks. Plaster and mandala dresses multiply a grey shade map of the stone (`shadeFor()`) so joints show: Joe found the flat colour disorienting when walking with two palettes in `PALETTES` (keys are places, not colours): **painting** (default; Joe's second image, the five Buddha families: E blue, S orange, W crimson, N green, gold ground, centre Vairocana so the dome is white; centre depends on the practice, Joe will ask Lama Caroline about practice-specific versions; he will NOT share the sadhana without her permission) and **drawing** (the first image). The mandala dress is Joe's idea and the main one: the NgalSo Borobudur mandala read as a plan (lower edge east; its inner square has the Kālacakra direction colours, east black, south red, west yellow, north white). Ten square bands = walkway + balustrades 1-5 alternating with galleries 1-4 (`band()`: bands 1-5 take the side colour `OUTER`, 6-10 white); top platform `INNER` per side; rings white/red/navy = circular terraces; yellow ring = summit lotus base, black = dome; plaza navy; Buddhas gilded, stupas stay stone. Platforms are built as four wedges (`wedge()`) so each side can be coloured; merged parts carry vertex colours (`c:`), instanced parts instance colours worn only in that dress (`userData.ic`). Colours in `MC` were sampled from the image. **Image overlay** (internal only, no control on the page): `window.__boro.overlay(url, {size, rot, opacity})` projects an image straight down on every material (shader patch `patch()`, shared uniforms `OV`); plan view up-vector fixed to east-down. Sources: Joe's photos, plans, the 1973 Kāmadhātu survey drawing (walkway 7.1 m, 3.5 m high, water channel), a scaled plan (stupa rings 51/38/26 m), the Gunawan cross-section (4:6:9). |
| `resources/` | Imogen-specific images/assets |

## Notes
- All internal links in `imogen/` use relative paths — keep them that way.
- `lab5-backup.html` and `staging-*.html` are WIP/scratch files; may not be linked from the hub.
- When adding a new lab, add it to `index.html` too — but only once it's ready to be shown in the gallery.
- Audio files for Apocrypha live at `/resources/` (root), not inside `imogen/`.
