# Freeholds — design

An original turn-based strategy game set in the Evershroud Isles. It is in the
genre of the 1994 colonial-trade classics: found settlements, work the land,
trade, outgrow your patron, rebel, and win the land by force. It borrows the
genre's *mechanics* (documented publicly in the FreeCol manual) and none of any
existing game's names, art, music, text or setting.

Joe's decisions, 2026-12-17:
- **End goal:** your freeholds rise in revolution against your own great power,
  win their freedom, and then conquer the isle.
- **Time:** one turn is one Berynian month, ten turns a year.
- **Fighting:** all of it (raids, sieges, war with the rival powers, the
  revolution, the conquest), with difficulty levels.
- **Pacing:** left to Claude. See *Milestones* at the end.

---

## 1. The board

- **The isle:** 82 × 57 square tiles (each is 24 px of the Comprehensive Map).
  This is the map built in the sandbox look test.
  - Ground types: meadow, moor, plains, scrubland, marsh, fungal loam, wastes,
    salt flats and tundra.
  - On top of the ground: woods (pine, broadleaf, olive, palm or fen), hills or
    mountains, and roads.
  - The painted maps lead; the 3D model only supports them. Ranges were traced
    from the map's hatching, plus hand corrections.
- **The Avernum:** a second layer on the same grid. It is reached through the
  shared entrances: Gunnar's Rest, Forbidden Cove, Lamyan Cenote, Jornath and
  Volkyr Grotto. It comes in a later milestone (see §12).
- **The edge of the world:** the map is ringed by fog banks.
  - A ship that sails into the fog makes for the overseas empires, which are
    off the map: Xondara, Zhi-La, the Killian Jarls, Cadal Jaan, Soggchynen,
    Jylsbern, Ulfgaard and Mehrag.
  - It can only get through while the **sea lanes are open**: the fog thins at
    the edge when they are, and thickens when they close.
  - Sea lanes use the Berynian season chances, rolled once per game month from
    the game's seed:

    | Season | Chance the lanes are closed |
    |---|---|
    | Mist's Rise | 95% |
    | Sea's Clarity | 40% |
    | Clear Skies | 10% |
    | Mist's Fall | 50% |

  - Sailing within the isle's own waters is never blocked.
- **Movement:**

  | Unit | Moves per turn |
  |---|---|
  | Foot | 1 |
  | Cart or rider | 2 |
  | Ship | 4–6 |

  | Terrain | Cost to enter |
  |---|---|
  | Woods | 2 |
  | Hills | 2 |
  | Marsh | 2 |
  | Mountains | 3 (impassable for carts) |

  A road makes any tile cost ⅓.

## 2. The powers

You pick one great power. It is your **Crown**: your patron at first, your
enemy in the end. The other powers are rival companies.

| Power | Capital | Leaning (first draft, to be tuned) |
|---|---|---|
| Silt | Silt | Trade: prices move half as fast for you |
| Azure | Azure | The sea: ships +1 move, a coaster at the start |
| Caldwell | Caldwell | Building: each carpenter makes 1 more works |
| Margraeve-Duskhaven | Dusk | Arms: +50% when attacking |
| *Dwarven Union (candidate)* | *Gunnar's Rest* | *Starts below; Avernum milestone* |

Each power's **capital is a real city on the map**, unlike a distant European
port, and it is your home market. You reach it overland, along the roads, or
by coastal ship.

The consequence matters later. When you revolt, the Crown's host marches out
of a city on your own island.

## 3. Founding

- **The start:** you begin with one **cart** at your capital: 3 souls, 40
  provisions, 2 moves. Driving it onto a suitable tile and choosing *Found* makes
  a **freehold**. The cart becomes its first three souls.
- **Where you may found:**
  - Not on mountains, open water, or a tile an independent or a rival already
    works.
  - Not within 2 tiles of another settlement.
  - Hills are allowed but feed poorly.
- **Coastal freeholds** (next to sea or coast) can build a quay and fish. Later
  they can build a slipway and ships.
- **More carts** (as built, see §13): a freehold raises a cart for 40 works,
  or the market sells one for 200 gp. A cart comes with a hired carter and can
  drive empty. Souls who board it leave the freehold: that is the population
  cost. Founding needs at least one soul aboard; the cart stays to haul.
- **Charters from the capital:** the Crown also sells charters for new
  settlers, and the price rises with each one bought.
- **The work radius:**
  - A freehold works its own tile plus the 8 around it.
  - The centre tile works itself. It always gives food plus one raw good from
    its ground, with no soul needed.
  - Each other tile needs one soul assigned to it.

## 4. Land and goods

The goods are the 19 already priced in the Exchange (`exchange.html`), so the
two pages share one economy. There are three extra goods that are never
traded (*abstract*).

**Raw goods, from the land:**

| Good | Where it comes from |
|---|---|
| Grain | Meadow, plains, scrubland; less on moor, marsh, tundra; a little on hills |
| Fish | Coast and sea tiles (needs a quay). Eaten fresh, or salted with Salt into Salted Fish |
| Timber | Any woods |
| Wool | Moor and meadow (sheep) |
| Copper | Hills and mountains, mostly in the east |
| Tin | Hills and mountains, mostly in the west |
| Iron | Mountains only, and scarce: the bulettes eat it, so it is rarely above ground |
| Salt | Salt flats; coastal pans |
| Amber | Shallow coast tiles in the east and the atolls |
| Fungus | Fungal loam; plenty in the Avernum |
| Blackleaf | Warm scrubland and plains (a leaf crop) |
| Incense | Resin from olive and palm groves (the warm south-west) |
| Botanical Specimens | Marsh, fen and the Withering Fields |
| Artifacts | Found, not farmed: ruins, the wastes, exploring |

**Finished goods, from workshops:**

| Input | Output | Workshop |
|---|---|---|
| Grain | Ale | Brewhouse |
| Grain from warm plains, through a vinery | Wine | Vinery |
| Copper + Tin | Bronze | Foundry (the isles' answer to scarce iron) |
| Bronze or Iron | Weapons/Armour | Armourer |
| Amber, Wool or Incense | Luxury Goods | Atelier |
| Fish + Salt | Salted Fish | Saltery |

**Abstract goods (never traded):**

| Good | What it is | Where it comes from |
|---|---|---|
| Works | The labour that raises buildings, carts and ships | Timber, worked in the carpenter's yard |
| Accord | Freeholder sentiment (see §8) | The moot hall |
| Renown | The good name that draws settlers from the capital (see §5) | The shrine |

Notes:
- **Prices.** Base prices come from the Exchange's availability scores and
  seasonal multipliers. The scores are hand-tuned for every town, so they
  give the in-game prices at each market directly, and they are deterministic.
- **Selling.** Each sale drags a good's price down at that market, and prices
  recover slowly.
- **Specials.** Some tiles carry a special (a seam, a bed of amber, a rich
  grove) that doubles one good. These are placed by seeded hash, never by
  `Math.random`.

## 5. People

- **Food and growth:** each soul eats **2 food** a turn. When a freehold's
  store reaches **200 food**, a new soul is born from it. If the food runs out,
  a soul starves.
- **Kinds of soul:**

  | Kind | How they work | Can they learn? |
  |---|---|---|
  | Freeholder | The ordinary soul; good at anything | Yes |
  | Bondsman | Worse at everything | From independents, yes; at school, yes |
  | Vagrant | Worst | Only through schooling (becomes a bondsman, then a freeholder) |
  | Experts | Double the output of their trade, or more | Already skilled |

- **Experts:** master brewer, foundryman, amber diver, shepherd, timberwright,
  pathfinder, speaker (makes Accord), priest (makes Renown), veteran (fights
  better), and so on.
- **Where skills come from:**
  - Bought or trained at your capital, except native crafts.
  - Learned at an **independent** settlement, one soul each.
  - Learned on the job: a freeholder kept at the same outdoor work for a long
    time may become an expert.
  - Taught at your own school, then college, then academy.
- **Settlers arriving:** as Renown builds up at your capital, new souls arrive
  on its docks. The early arrivals include bondsmen and vagrants.

## 6. Buildings

- **Every freehold starts with:**
  - a moot hall (Accord, up to 3 speakers);
  - a carpenter's yard (timber into works);
  - a smithy;
  - a storehouse holding 100 of each good;
  - a shrine (1 Renown a turn with no priest).
- **Built with works and bronze**, gated by size:

  | Size | Can build |
  |---|---|
  | 3 | Palisade, then a fort |
  | 4 | Quay, school |
  | 6 | Bigger workshops (×2 output) |
  | 8 | Slipway (ships), college, stone walls |
  | 10 | Academy |

  The workshops are the brewhouse, foundry, armourer, atelier and saltery.

## 7. The Crown's cut

- **The tithe.** The Writ of Freeholding says a tenth of extracted resources
  goes to the Brine Alcazar. The cut starts at **a tenth** of every sale at
  your capital.
- **Raises.** Now and then the Crown raises the cut. Difficulty sets how
  often and how far.
- **Refusing a raise.** You may refuse. Your freeholders then make a show of
  it: a cargo of one good is burned on the quay. The Crown **embargoes that
  good** at its market until the arrears are paid.
- **The overseas empires** are outside the Crown's reach. Their prices are
  better, but you can only reach them in an open season.

## 8. Accord — the road to revolution

- **At the start**, every soul is **Crown-loyal**.
- **Speakers** in the moot hall produce **Accord**. Accord turns loyal souls
  into **freeholders of the cause**.
- **Effects on a freehold:**

  | Cause share | Effect |
  |---|---|
  | Over 50% | Every worker makes +1 |
  | 100% | Every worker makes +2 |
  | Too many loyal souls (more than 6 by default) | −1 |
  | Far too many loyal souls (more than 10) | −2 |

- **Charters of the cause.** Accord also earns **charters of the cause**: a
  short list of standing boons you pick as thresholds are passed. Examples:
  - land bought from independents at half price;
  - workshops that never waste input;
  - the Crown's wars no longer drag you in.

  These are written for Evershroud, not borrowed.
- **Declaring.** When **half of all your souls** are of the cause, you may
  declare the freeholds free. This is a one-way door.

## 9. War

- **Arms:** any soul can take up arms (Weapons/Armour) and become a **militia**.
  With horses they become **riders**.
- **Promotion:** winners may be promoted:
  1. vagrant to bondsman;
  2. bondsman to freeholder;
  3. freeholder to veteran.
- **Bronze guns** are strong in sieges and weak in the open. Iron is too
  scarce for cannon, so the isles cast them in bronze.
- **Ships:** coaster (2 holds), trader (4), galleass (6), cutter (armed) and
  warship (the Crown's, until you are free).
- **Combat:** attack against defence, with modifiers:
  - terrain (hills and woods help the defender);
  - walls;
  - veteran status;
  - ambush;
  - an artillery penalty in the open.

  The result uses a seeded roll, so a replay of the same game is the same
  game.
- **The revolution:** your Crown sends its **host**.
  - It marches from its capital, with ships along the coast.
  - It grows from turn one: the Crown adds to it whenever your Accord makes it
    nervous.
  - **You win the revolution** when the host's land forces are broken and you
    hold every freehold it took.
  - **You lose** if it takes all your freeholds.
- **The conquest:** freedom is half the game. Then **take the isle**: every
  other power's capital, by arms or by surrender. Rival companies may revolt
  against their own Crowns too, so there could be several free leagues
  fighting it out.
- **Difficulty levels:**

  | Level | Character |
  |---|---|
  | Settler | Kind |
  | Freeholder | Normal |
  | Margrave | Hard |
  | Archduke | Very hard |

  Difficulty sets:
  - how fast the Crown raises the cut;
  - the size and growth of the Crown's host;
  - how many loyal souls a freehold tolerates before the penalty;
  - how quickly independents take offence;
  - how aggressive the rivals are;
  - how fast prices fall.

## 10. The independents

The existing freeholds, hamlets, goblin camps and ranger posts are neutral.
They never expand, but they work the tiles around them: one ring, or two for
the larger ones.

- **Tension:**
  - Building near them and using their land raises tension.
  - Distance and trade lower it, and gifts lower it most.
- **Mood:** high tension brings demands, then raids. Contentment brings gifts.
- **Teaching:** each teaches one craft and wants particular goods. A pathfinder
  who visits learns both.
- **Land they work:** it can be bought or taken. Taking it is remembered.
- **Their attitudes** are already in the look test, deterministic per
  power: Welcoming, Friendly, Content, Indifferent, Wary or Alarmed.

## 11. Rivals

The other powers run companies of their own: they found, trade, quarrel with
independents and, in time, perhaps revolt.

- **Early rivals:** they follow simple, deterministic plans, which is enough
  for the first milestones. Smarter rivals come later.
- **Diplomacy:** peace, war, and trade of freeholds by treaty.

## 12. Milestones

1. **Found and grow.**
   - The cart moves on the tile map.
   - Found a freehold.
   - The freehold screen: assign souls to tiles and buildings.
   - Food and growth.
   - Production of raw goods and works.
   - End turn, with the date advancing one month.
2. **Market.**
   - Carts carry goods to your capital.
   - Sell and buy at Exchange prices, with price drift.
   - The Crown's cut.
   - Fit out more carts (the population cost).
3. **Workshops and buildings.** Finished goods, the build queue and sizes.
4. **Independents.** Tension, trade, learning, land.
5. **Sea.**
   - Ships and coastal trade.
   - Fog at the map edge.
   - Overseas empires in open seasons.
6. **Rivals and war.** Arms, combat, sieges, difficulty levels.
7. **Accord and revolution.** The Crown's host, then the conquest of the isle.
8. **The Avernum.** The second layer and the Dwarven Union.

The game lives in the sandbox while it is a test. It moves to its own page
once Joe has played milestones 1 to 3 and is happy with them.

## 13. As built (2026-12-17): milestones 1 to 3

Joe asked for the town building to come in with the market, so milestones 2
and 3 were built together. These are the numbers in the sandbox.

**The land.**
- Specials sit on about 3.5% of tiles, by seeded hash: deep loam, old growth,
  fat pasture, copper seam, tin seam, iron lode, salt spring, fairy ring,
  blackleaf patch, resin grove, rare flora, herring shoal, amber bed. Each
  doubles one good. A small coloured mark shows them on the map.
- Water tiles give Fish (4 on the coast, 2 at sea) and, in the east, Amber,
  but only to a freehold with a quay.
- With a cart selected, hovering a tile shows the 3×3 a freehold there would
  work, its own tile's yield, the best farm land, other goods, the shore,
  specials, and how many tiles others already work.
- The number pad (or digits) steps the selected cart one tile.

**Buildings.** Level 0 means not built. Every freehold starts with level 1 of
the moot hall, shrine, carpenter's yard, smithy and storehouse. Each working
building has 3 places.

| Building (levels) | Workers make, per worker and level | Cost in works (bronze) by level | Size gate |
|---|---|---|---|
| Moot hall, moot house, assembly hall | Accord 3/4/6, plus 1/2/3 free | –, 64, 120 (50) | 1, 4, 8 |
| Shrine, chapel, temple | Renown 2/3/4, plus 1/1/2 free | –, 52, 120 (30) | 1, 3, 6 |
| Carpenter's yard, joinery, timber mill | Works from Timber 3/6/9 | –, 52, 120 (50) | 1, 3, 8 |
| Smithy, foundry, bronzeworks | Bronze from 1 Copper + 1 Tin, 3/6/9 | –, 64 (20), 160 (50) | 1, 4, 8 |
| Armourer, arsenal | Weapons/Armour from Bronze or Iron, 3/6 | 52, 120 (50) | 1, 6 |
| Brewhouse, great brewhouse | Ale from spare Grain, 3/6 | 40, 120 (50) | 1, 6 |
| Vinery, wine press (warm ground only) | Wine from spare Grain, 3/6 | 40, 120 (50) | 1, 6 |
| Atelier, guild atelier | Luxury Goods from 2 Wool, Incense or Amber, 3/6 | 52, 120 (50) | 1, 6 |
| Storehouse, warehouse, great storehouse | Keeps 100/200/300 of each good | –, 80, 120 (20) | 1, 1, 6 |
| Quay (shore only) | Lets souls fish | 80 | 4 |
| Palisade, fort, fortress | Defence, for when war comes | 64, 120 (100), 320 (100) | 3, 6, 8 |
| A cart | A cart and carter at the gate | 40 | 1 |

- "Spare grain" is what is left after the souls have eaten: brewers never
  starve a freehold.
- **The build queue:** one project at a time. Works pile up in the store (they
  never spoil); the project completes at month's end once the works and bronze
  are there. *Pay* finishes it at once: 4 gp for each missing works, plus the
  market's buying price for missing bronze.

**Accord, for now.** 50 Accord wins one soul to the cause. Over 50% of the
souls gives every worker +1, 100% gives +2. More than 6 loyal souls gives −1,
more than 10 gives −2. (Declaring comes in milestone 7.)

**Renown.** Shrines' Renown is pooled for the company. At 60 (then 80, 100, …)
a family of settlers arrives at the capital and waits at the market, free to
take aboard.

**Carts.** Two holds of up to 100 of one good each, up to 4 souls riding,
bread eaten at 1 per rider a month (a carter eats nothing). With no bread,
riders get a month's warning, then one is lost each month. At a freehold's
gate, click a hold to unload or a store to load; souls board or alight; bread
comes from the food store, 10 at a time.

**The market at your capital.** Opens when a cart ends its road there.
- Prices are read live from `exchange.html` (names, base prices, availability
  scores, seasonal multipliers), with the Exchange's own formula. The game's
  date drives the determinant instead of the real one, and the location is your
  capital. If the Exchange cannot be read, the market is shut.
- Buying costs 25% more than selling.
- Each sale of q units multiplies that good's price by (1 − 0.0015q), each
  purchase by (1 + 0.001q); Silt's are halved. Prices recover 8% of the gap a
  month.
- Settlers: free if Renown brought them, or engaged at 150 gp, then 30 more
  each time. Each brings 10 bread. A cart costs 200 gp; bread 1 gp each.
- **The Crown's cut** starts at 10 in 100 of every sale. After a sale there is
  an 8% chance of a raise of 1 to 4 (cap 70). Refusing burns up to 100 of the
  good just sold in the freehold that holds most of it, and the Crown embargoes
  that good until arrears of 60× its price are paid.
