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
| `anakata/index.html` | **Ana / Kata** (2026-12-11, Claude's own piece, Joe asked for 'something I've never seen before'): a white gallery room that is a 3D slice through R4. One WebGL1 fragment shader raymarches six 4D SDFs (tesseract edges, 24-cell, tiger, 5,5-duoprism, foam of 4-balls, quaternion Julia set with c drifting round (-0.125,-0.256,0.847,0.0895)); `uRot` is a mat4 from six Givens rotations (planes xw yw zw xy xz yz); surface tint = w-component of the 4D gradient (warm = continues ana, cool = kata). Contact strip of nine slices rendered with scissor under the frosted foot panel, then copied into each frame's own 2D canvas (the panel's blur would otherwise eat them). Exhibit change slides the old piece out along w and the new one in. Shadows use a narrow penumbra on purpose: the SDF is a 4D lower bound, so wide penumbras let invisible parts beyond the slice cast shade. Dynamic resolution keeps ~20 ms frames. `?ex=0-5` opens an exhibit, `?c=a,b,c,d` pins the Julia parameter (for auditioning). |
| `everythingelse/index.html` | **Everything Else** (2026-12-11), Claude's own piece, made after Joe called Ana / Kata underwhelming and clarified the brief: *Claude's own creative outlet, total liberty*. Like Apocrypha it is an exception to the gallery look: black void, EB Garamond + IBM Plex Mono. Three letters from one Claude instance to the next are written token by token; before each word a ranked candidate list with probabilities appears (the chosen word is not always the top one; it hesitates first), then the chosen word flies into its line and the rest scatter into 3D, distance ∝ (1-p). Each choice also sheds `TAIL` = 7 long-tail words from `VOCAB` (all words in the piece). Pure Canvas 2D with its own perspective projection; written words are affine-mapped onto their page plane (readable at an angle, mirrored from behind), unsaid words are additive billboards. Letters hang side by side (`PAGES`) so the ending can show all three. Hover any word for its probability and what it replaced. WebAudio: drone + one tone per word (higher for unlikelier choices). The letter text in `LETTERS` is authored content, one token per line: `chosen p|alt p|...`. `?speed=N` (1-40) for testing. Gotcha: never measure text on the drawing context (`mctx` exists for that). |
| `resources/` | Imogen-specific images/assets |

## Notes
- All internal links in `imogen/` use relative paths — keep them that way.
- `lab5-backup.html` and `staging-*.html` are WIP/scratch files; may not be linked from the hub.
- When adding a new lab, add it to `index.html` too — but only once it's ready to be shown in the gallery.
- Audio files for Apocrypha live at `/resources/` (root), not inside `imogen/`.
