# Sarah and the Fading World: Game Guide

**This is the design source of truth.** Read it before changing anything. It covers how the game plays, the style guide, the story and characters, every branching or optional path, and the open questions.

The other docs have narrower jobs:
- `README.md` is the player walkthrough (step by step, with prices and controls).
- `STORY_AND_HANDOFF.md` holds the working rules, the code map and the change log.

If any of them disagree with this guide, this guide wins. Fix the other file.

Last updated: 2026-12-27, from the build at the tip of branch `claude/project-thread-eqpv2o` plus local, unpushed edits.

---

## 0. Before you touch anything

### Who decides
Sarah (GitHub `ssukin`) owns the game. Her latest stated decision always wins over code, docs or your own ideas. When something isn't decided, ask her and don't invent it. Section 9 lists the open questions.

### Her standing rules (all still in force)

**Publishing**
- Never publish to GitHub unless she says so in that message. That means no push, no PR and no merge.
- Permission to push covers only the batch she named. It never covers merging into `main`, which is what GitHub Pages serves as the live game.

**Where to work**
- Work locally.
- Her test folder: `C:\Users\sarah\OneDrive\Documents\ChatGPT\Game`.
- Her test link: `file:///C:/Users/sarah/OneDrive/Documents/ChatGPT/Game/index.html`.
- Never write to her `GitHub\art_game` or `GitHub\CodingwGPT` folders.

**Building and testing**
- Build only when she clearly asks. If she asks for ideas, only suggest.
- Make exactly the fixes she reports, and don't redesign around them.
- Test every change in a real browser (Playwright) and look at the screenshots.
- Update `README.md` when gameplay changes, and this guide when design changes.

**Workflow**
- Keep all game work in one ongoing thread. Don't start new threads per ask.
- Keep ideas simple, with no invented lore or extra backstory.

**Inspiration**
- Super Paper Mario (Wii) for the look.
- Animal Crossing for the cozy town and characters.
- Link's Awakening (Switch) for puzzles and item-gated exploration.
- No Nintendo characters, names, art, music or levels. Every design must be original.

**Clear design (Sarah, 2026-12-28)**
- What is background and what is interactive must be clear from the drawing alone. If it looks solid you can land on it; if it looks breakable it breaks. See "Background vs interactive" in the style guide.
- Shaking trees is always allowed, from the very start.

**Buddies, digging, doors and bosses (Sarah, 2026-12-28 playtest)**
- **Only the equipped buddy acts.** Every buddy skill is on Q and checks who is equipped, everywhere: on the ground, on a cart, in a mine, at a dock, in a boss fight. Space never fires a buddy skill. With the wrong buddy out, a short locked hint says who can ("Reel can do that. Press E to switch buddies."). Never switch buddies for the player.
- **Digging is Scoop on Q, downward only, into red clay only.** No sideways digging through walls, no gritty dirt, no Dab-spotted seams, no "!" over diggable spots (the red clay is the sign). One shared look for every dig: Scoop's downward thrust and red clay flying up (`setScoopDig(0,1)`, `DIG_FX`).
- **Floors that give way show a small paper tear** (`paperTear()`): cracked planks, the gallery floors and the yard floor before the freight tunnels. Red clay means "dig here"; a tear means "this will fall". Never mix them.
- **Locked doors wear a big padlock on crossed chains** (`drawPadlock()`), visible from a distance, and trying them gives a short reason. When a door unlocks, the padlock drops off on screen. A door behind you that can't be used is not "locked": open it again or show why (rubble), never a painted door that does nothing.
- **Boss rooms lock until the fight is over** (padlocks on both doors, "Locked until the Burrower is beaten."), and there is **always a Save Block right before every boss room**.
- **Swing rings swing.** Reel hangs Sarah from any swing ring like a pendulum. Left/Right pump, Q grabs the next ring, Up lets go and she flies with the speed and direction of that moment, so timing decides how far she goes. Every gap has some forgiveness for a well-timed jump.
- **Show the reward.** When beating something drops a reward elsewhere (the trampoline in the gallery pits), the camera pans to show it arrive, then comes back. Nothing can hurt the player while the camera is away.
- **Chapters don't leak.** No exit, shortcut or return tunnel in one chapter leads back into the previous one. Shortcuts stay inside the chapter.

**Puzzles (Sarah, 2026-12-28)**
- The game should feel AAA. Puzzles must be fun to figure out, like Mario, not only fetch-and-return errands.
- Good puzzles here: put things in the right order (rainbow blocks), use a tool on something in an unexpected way (break the prize wheel off for the cart), read the environment (a pit in the Burrower's path), climb with a skill (wall jumps).
- Hints are pictures or a character's line, set up earlier where possible (the Dab-revealed rainbow sign before the rainbow blocks; Nutty Nancy before the speakeasy password).

---

## 1. The game in one paragraph

Sarah is an artist in a paper-craft town that lives in a giant sketchbook, and every place in it is a page. On the morning of the Town Art Festival the sky tears, because the town's **designer** has just died. Without a designer, the pages start to lose their color. A new **second floor** with **six rainbow doors** appears above the festival. Each door is a trial, and whoever finishes all six becomes the new designer. Sarah is chosen. Through each door she gains a **buddy**, a **skill** and an **object** that she brings home and places in town.

The game is a 2D side-scrolling platformer with a hub town and levels branching off it ("spokes"). It also has light RPG parts: XP, an inventory, shops, cooking and fishing.

---

## 2. How the game plays

### Controls

| Key | Action |
|---|---|
| A/D or ←/→ | Move |
| W / ↑ | Jump; climb up a ladder |
| S / ↓ | Climb down; crouch, hide behind crates, crawl through low gaps |
| Space | Talk, open, use, go through a door (**one press**); advance dialogue |
| Q | Use the equipped buddy's power |
| E | Swap buddy |
| I | Pockets (inventory) |
| R | Go back to the last checkpoint |
| Esc | Close any window |

Arrows plus Space pick dialogue choices.

A pink **!** over Sarah means something nearby can be used with Space. The on-screen Activate button does the same thing as Space.

**Touch controls (phones and tablets).** The **📱 Touch controls** button by the title shows on-screen buttons that send the same keys as the keyboard, so every new mechanic works on a phone for free. The buttons: cross pad (arrows; ▲ is jump, and the pad reads the thumb's position so a corner or a slide holds two directions for one-thumb running jumps, wall jumps and swing let-go), Space, Q, E (Tab in a shop window), Pockets (I), Back (Esc), R, and ✕ to hide. Each finger is tracked on its own, so two buttons can be held at once. A hidden text box mirrors the speakeasy password box so the phone keyboard can type into it. Sideways, the pad sits over the game and the page fits the screen; upright, it sits under the game. **Rule:** any new key a mechanic needs must also get a touch button.

### Buddies (one equipped at a time; Q uses it)

| Buddy | What it is | Where Sarah gets it | Q does |
|---|---|---|---|
| **Dab** | Paintbrush | Mrs. Maple's grandmother's chest (Level 0, Part 1) | Paints faded or hidden things back into view: signs, steps, dock, shells, gems. Hidden doodles pop into coins. |
| **Nib** | The designer's pencil | Festival, above the art-supply stand (revealed by Dab) | Jab attack. It flips Hermit Smudges. |
| **Reel** | Fishing pole | Shipwreck chest (Level 1) | Fishing, and hooking **any ring**, by the ring rules below |
| **Scoop** | Shovel | Old toolbox in 2-2's Abandoned Spur | Digs down into red clay (floor patches, mine plugs, Burrower pits and pillar footings), the Undertown fossil, and strikes the Burrower |

**Reel's ring rules** (Reel explains them in Level 1, and every level must follow them):
- A ring overhead swings you.
- A ring across a gap (on a rock or the far bank, also from a boat) pulls you over.
- A ring on something that moves (a boat, a cart, a drawbridge) pulls that thing to you.

### Health, damage, death and saving

**Health and damage**
- Sarah starts with 10 health. Each level up adds 5 and refills health.
- Getting hurt shows a shake and flash only, with **no text**.

**Running out of health**
- A "Sarah crumpled up!" card appears.
- The game then reloads the **last Save Block save**, and anything since that save is lost.

**Saving**
- The game saves **only at Save Blocks** (yellow blocks with a face). There is no autosave anywhere.
- Saving does not heal Sarah.
- Saves live in the browser (`sarah-fading-world-save-v1`). Buttons under the game download or load a `.json` backup.

**Checkpoints** (separate from saving)
- R and falls send Sarah back to the last checkpoint.
- Checkpoints never save the game.

### XP
- Every creature gives XP. Lv 2 needs 15 XP, and each level after that needs 10 more than the one before.
- A level up freezes the game, shows confetti, adds 5 max health and refills health.
- The Journal pocket lists every creature: how to beat it and how many Sarah has beaten.

### Pockets (inventory)
- Pockets are Items, Key Items, Buddy, Journal and Hints. Opening Pockets pauses the world.
- Hints shows the current goal and a checklist.
- Key items can't be sold.

### Shops, cooking and trading

**Shops.** Every seller uses **the same pop-up shop window**: a grid of items, quantity −/+, the total and coins, then Buy, Back and Leave.

| Seller | What they sell |
|---|---|
| Mr. Tally (Odds & Ends) | Buys and sells (he is the only one who buys) |
| Polly (Paws & Claws) | Dog Food, Bait ×3 |
| Inka (Art Supplies) | Balloons |
| 2-1 villager | Ball of Clay, Pot |
| Clay Store | Ball of Clay, Pot |

A new seller must use this window (`openVendor` / `VENDORS`), not a dialogue menu.

**Cooking and potions.** Chef Crumb and Madame Fizz use the same window in a recipe mode, with **All recipes** and **Can make** filters.

**Breakfast Plate (recipe, Sarah 2026-12-27):** 2 Fresh Eggs + 1 Turkey Bacon, cooked by Chef Crumb, restores 6 health. The recipe card is found in 2-2 (see secrets). **Turkey Bacon isn't in the game yet**: it comes once Sarah starts **farming**, a planned future feature. Until then the cooking window shows the card as "Bacon comes later" and the ingredient as "Turkey Bacon (farm, later)" so it never looks like a bug.

**Other trades**
- Marina: 3 Seashells for the Shell Shield.
- Waffles: Dog Food for 3 Fresh Eggs.

### Fishing
- Equip Reel and press Space or Q at a fishing spot.
- When the bobber is yanked under, press Space or Q within 2 seconds.
- Bait makes bites faster and rare fish more likely.
- Each water has its own fish: the lake, the sea and the canal. The README has the table.

### Trees
- Space beside a tree shakes it. Shaking is **always allowed**, from the very start; no tree waits for a later point in the story. On the first road, taking the ladder shakes the ladder tree too. The first shake drops **exactly 2 apples**, and every tree shows 2.
- Later shakes have a 50% chance of a Branch, 10% of a falling Smudge, and 40% of nothing.

### Bottom-of-screen messages (strict)

**Allowed:**
- item gets ("Got …!")
- saves
- locked or blocked hints ("Locked. The doors open in rainbow order.")
- shop and recipe confirmations inside their own windows
- the response when the player chooses to inspect something
- the response when the player uses an item from Pockets

**Not allowed:**
- damage text
- narration of what's on screen
- jokes about what just happened
- "Whoosh!" travel lines
- edge-of-map notes
- tutorial text where a picture would do

`sayToast()` drops any text containing "(-N health)".

### Dialogue and narrator lines (strict)
Sarah, 2026-12-27: describing what you see on screen should not happen. Dialogue and Narrator lines are **for moving the plot along, not for explaining gameplay**, unless the player would truly be stuck without it.

**Not allowed:**
- Lines that describe what is already on screen. For example: "Down the shore, someone is waving a claw…", "Inside, the lighthouse is gray from floor to ceiling…", "She's standing on a landing above a pottery village…".
- Lines that tell the player what is obvious. For example: "Some Smudges fell out of the tear. Stomp them.", "RUN!", "There's a trampoline over there!".
- Travel narration when going back through a door.
- Repeating control hints the player already got.

**Allowed:**
- Plot beats the player can't see. Examples: the sky tearing, a flower far away losing its color, the reveal.
- Characters' jokes and reactions.
- The **first time** a buddy's control is introduced (once).
- A hint for something that can't be worked out by looking. Examples: Prickles can't be stomped; the Burrower is hurt only on its yellow tail.
- Responses when the player chooses to look at or use something.

---

## 3. Style guide

### Look
Paper craft, in the spirit of Super Paper Mario:
- Everything is a **cut-out card** with a white paper edge and soft shading.
- Characters are flat and flip paper-thin when they turn.
- Silhouettes are **rounded, crisp and never blocky**. Sarah has said this three times.
- Outlines are **thin and tinted from the fill color**, not heavy black.
- **Props are built from their real parts** (Sarah, 2026-12-28), the way Animal Crossing and Super Paper Mario draw furniture: a pottery wheel has a cabinet body, a splash pan, a wheel head, a foot pedal and its cord, with a bucket and sponge beside it. Never stand in a prop with two or three plain ovals and rectangles, and never label a prop with words (no "POTTERY WHEEL" text). If you can't say what each piece of a prop is, it needs more work.
- **One design per kind of thing, everywhere.** Every chest is `drawChest()`, shown whole (or through a rounded opening that shows the whole chest), never a boxy glimpse. Every pottery wheel is `potteryWheel()`. Reuse the shared helper instead of drawing a new version for one level.

### Canvas and text
- 960×540, with the ground line at `G=440`.
- Font: `"Trebuchet MS","Segoe UI",system-ui,sans-serif`, bold for labels.
- Ink color `INK="#2b2540"` is used for faces, text and accents.

### Drawing rules (code)

**Paper shapes**
- Draw every paper shape with `cut(buildPath, fill, opts)`. It adds the white edge, the tinted outline (`inkFor(fill)`), the drop shadow and soft top-light/bottom-shade (`paperShade`).
- Options: `{edge, line, shadow:false, shade:0}`.
- Don't draw big flat rectangles with `fillRect` for scenery.

**Shared helpers** (use them instead of inventing new styles)
- Wood: `woodGrain()` for any wood surface; `plank4()` for any wooden plank platform.
- Masonry: `bricks()` for brick and stone.
- Pottery: `vase()` / `drawStack()` for pottery; `potteryWheel(x,base,old)` and `trimBench(x,base)` for the studio and the nook.
- Chests: `drawChest()` everywhere.
- Scenery: `bgProp(()=>{...})` for anything Sarah can't touch (see "Background vs interactive").
- Buildings: `tileRoof()`, `archWin()`, `drawHouse()` for buildings.
- Shops: `awning()` and `bladeSign()` for shops.
- Light: `shadeBox()` for light falloff.
- Rooms: `wallpaper()` / `floorBlocks()` for interiors.
- Outdoors: `cloud()`, `tree()`, `caveWall()`.

**Variety and performance**
- For per-spot variety use `hash(x)`, never `Math.random()` in drawing. Drawing must look the same every frame, or it flickers.
- Loops of scenery must start on a grid of their own step: `Math.floor((camera-80)/step)*step`. Otherwise they jump as the camera moves.
- Keep it fast: skip shapes that are off-screen, and draw many small repeats (bricks, cobbles, distant houses) with plain fills, not `cut()`.

### Color
- **The town is always in full color.** Never gray or desaturate the hub.
- **No level or area is dulled as a whole** (Sarah, 2026-12-27: "for now it shouldn't be purposefully dulled in full"). Every level starts in full color. Gray is used *strategically*, on single things.
- The only gray moments are:
  - the brief flash after the judging, when the color comes fully back;
  - things that are faded on purpose so Dab can restore them (one gray flower, one sign, steps, a dock);
  - unopened rainbow doors.
- Level palettes:
  - **Town:** sunny sky blue, green grass, pastel shops.
  - **Level 1:** sunset and coral, in full color from the start. Lighting the lamp is still the payoff: the lantern glows and the beam sweeps the coast. (It used to be faded pink-gray until the lamp; that was removed 2026-12-27.)
  - **2-1:** warm terracotta village under a peach sunset.
  - **2-2:** brick kilns, warm tiles, darker caves.
- Common accents: yellow `#f4c84f`, pink `#e5577b`, cream `#fffdf6` / `#fff3d6`, sky `#7cc6f2`, teal `#17a398` / `#2fb3a7`, terracotta `#c8643c`, wood `#8d5a36` / `#a8714a`.

### Buildings
- Every store has its **own shape** that says what it sells: Pet Store doghouse, Hatter's giant hat, Toy Shop blocks, Bakery cupcake, Library book band, Weather observatory, leaning Lost & Found, cabinet-shaped Arcade.
- Every store has a hanging picture sign.
- **Houses (Sarah, 2026-12-27):** good shape, little decoration.
  - The walls are one rounded card that flares slightly at the base, with a smooth swept roof that has one soft highlight.
  - Windows are round-topped panes. No rectangle shutters or shades, no siding stripes, no corner trims, no stone bands.
  - Doors are arched, with a knob and a small lamp.
  - The 2-1 cottages follow the same rules (`drawHouse`, `drawCottage`).
- **Doors in levels** use `archDoor()`: an arched wooden door in a soft stone frame. Never a plain rounded rectangle.
- **Level 1 (2026-12-27):**
  - The lighthouse has curved sides, curved stripes, a gallery rail, a glass lantern room and a dome.
  - The wreck has a curved hull.
  - There's no floating coral in open water. Coral only grows on rocks.
  - Nothing floats without a reason: everything sits on the ground, on the sea floor or on a rock.

### Trees (Sarah, 2026-12-27)
- Every tree in every scene uses `tree(x, y, scale, color, apples)`: a woody trunk and **one crisp canopy outline** with solid light highlights.
- No soft or see-through blobs, no stacked circles with lines showing through, and no tiny fuzzy trees on far hills.
- Apple trees show **exactly 2 apples**. They are drawn with `drawIcon("Apple")`, the same art as the Apple that drops, and they disappear once the tree has been shaken.

### Calm backgrounds: a rule for the whole game (Sarah, 2026-12-27)
Sarah has called backgrounds too busy twice: the opening, then the stacked pots and clay walls in Level 2.

**Every scene's backdrop must be calm:**
- soft, low-contrast colors
- a few large shapes rather than many small ones
- no repeated busy patterns (dots, pinstripes, contour lines, per-brick highlights)
- distant things faded and simple (no windows or roof tiles on far houses)

Only the things the player touches or needs to notice get detail and strong outlines.

When you add scenery, add less than you think. Check a screenshot and ask whether Sarah and the things she can use clearly stand out.
- Level 2 now uses small stacks of 2 or 3 pots, spaced apart (never walls of pots). The far village has a few plain faded houses, the brick walls are soft with fewer beams, and the cave backdrops have fewer shapes.
- Bedroom: soft wide wallpaper stripes, with no dots, pinstripes or light beams, and one picture on the wall.
- Outside: plain rounded hills with no dashed paths or tufts, and only a few background trees.
- When adding detail, add it to things the player uses, not to the backdrop.

### Background vs interactive: design must tell them apart (Sarah, 2026-12-28)
The player should never have to guess what they can stand on, break or use. It must be clear from the drawing alone, with no text.
- **If it looks solid, it is solid.** A beam, plank or shelf drawn with the crisp ink outline must hold Sarah up. Example: the overhead beam across the 2-1 shelf drop used to be scenery she fell through; it is now a high road.
- **If it looks breakable, it breaks.** Every pot drawn with the crisp outline and a crack line can be stomped or bumped (it may hold a coin). Example: the bowl on the 2-1 yard table looked breakable and wasn't; it is now a cracked pot that breaks.
- **Approved look (Sarah, 2026-12-28: "I like how these pots are clearly in the background"):** the soft, outline-free, slightly faded pot stacks in the 2-2 studio. Match it for every background prop.
- **Scenery is drawn soft:** wrap it in `bgProp(()=>{...})`, which draws it at about 60% strength with no ink outline, no white edge and no drop shadow, so it sits back like the faded houses. Used for the 2-1 kiln, drying rack and pot stacks, the leaning plank, the kiln-room kilns, wall frames and studio stacks.
- **Interactive things keep the full style:** ink outline, white edge, drop shadow. Breakables also show a crack line; solid blocks have a light cap on top.
- **Doors and houses:** don't place a crisp house, door or set of steps that invites a try and then does nothing. Either remove it, draw it soft as scenery, or give it an answer on purpose. Example: the cottage and stone steps on the 2-1 canal bank were removed; the next cottage up the hill answers "Nobody's home, and the door is locked." when Sarah knocks. A failed try is only OK when it is on purpose and explained.
- **Moving ground follows the ground.** Anything that travels under or along the ground (the Burrower's bump) tilts with the slope, so on a hill it bulges out of the hill's surface instead of floating level.
- **No path labels.** Tunnels, track forks and doors that lead somewhere are not labeled with where they go (Sarah, 2026-12-28: "You can explore and find yourself"). Shop signs, EXIT signs and the Visitors/Staff puzzle signs are the exceptions.
- **Smooth transitions** (Sarah, 2026-12-28). A chapter's way onward is visible the whole time and changes state (boarded, then broken open), instead of a door appearing from nowhere. Connected spaces (the Working Kilns and the Freight Tunnels) join through open tunnel mouths, not doors.
- **Picture hints show every control** the mechanic uses (the cart hint shows Down, Up, and Left/Right).
- **Usable things never fade.** A valve wheel, ring or lever is drawn crisp with the gold Reel ring if Reel uses it (`drawRing3`), even in a room full of soft scenery. Pipes and paintings around it are scenery.
- **Placeholder shapes are not allowed.** Plain gray squares with an X were replaced by framed paintings with gray glaze running over them.
- When adding a prop, decide first: scenery (soft) or interactive (crisp). Never mix the two looks.

### Words on screen (Sarah, 2026-12-27)
Use words **sparingly, and only on signs and shop signs** (a signpost, a shop's hanging sign, a house name plate, a contest placard). Don't write words on props, crates, bags, creatures or backgrounds.

Already removed:
- the crate labels by Mrs. Maple's house ("ART STUFF", "FRAGILE", …)
- the floating "GRANDMA'S CHEST" and "PRICKLES" labels
- "(on loan)", "~ run! ~", "HIGH SCORE: KEVIN" and the arcade cabinet words
- the dog-food bag lettering (now a bone picture) and the bait price
- "far below…"
- 2-2's floating "THE FOLDED PAGE DOOR", "SCOOP · Q" and "LIFT" labels, and its boss tip line

HUD, menus, title cards and mini-game instructions are not part of the world and are fine.

### Hints and signs
- Prefer **pictures over words**: picture signs, clue pictures on objects, Dab-revealed drawings.
- Keep signs few and short, and the text must fit its board.
- Levels don't explain each section in text.

### Writing and dialogue
- Dialogue is gentle and funny, in short lines, in comic speech bubbles.
- Characters speak for themselves. A Narrator only opens the game.
- No narrator asides in parentheses.

---

## 4. Story (decided)

### The designer and the doors
- The world is a sketchbook, and each place is a page.
- The town was drawn by **the designer**. Who the designer was **does not matter**, and it is **not Grandma**. Don't add a backstory.
- The sky tearing on festival morning is the moment the designer died. Without a designer, the color fades: page by page, in the levels. **The town itself stays colored** (Sarah, 2026-12-26: "Don't make the town actually gray").
- When the designer died, a **second floor** with **six rainbow doors** (red, orange, yellow, green, blue, purple) appeared above the festival. Each door is a trial, and whoever finishes all six becomes the new designer.
- **Nib** is the designer's pencil. He fell from the sky and waited for one person. Finding him is the sign that Sarah was chosen.

### Hints before the reveal
- Gus says the floor above the elevator wasn't there yesterday.
- Mrs. Maple says her grandmother's chest would open "on the day the town needed it" and that she'll explain "after the festival."
- Mr. Umber says "today of all days" and won't explain.

### The reveal (after the judging)
1. Juniper wins with "Our Town, in Color".
2. The festival flashes gray as Smudges soak up the color.
3. Beating them brings the color back.
4. Mrs. Maple explains the designer, the fading and the doors.
5. She ties the balloon dog to Sarah's backpack. The dog floats her up to the second floor, and the red door opens.

### Rainbow Stars (Sarah, 2026-12-28; replaces the placed town objects)
Each **full level's boss** drops a **Rainbow Star** in that level's color (chapter ends in between give none). The star falls from the sky, spinning, and Sarah holds it up while it shines (`starCeremony`): all original art, a paper star with soft points, a white stitched inner line and two little eyes. It's given before anything else at the win, so nobody can leave without it.

Back in town, each star goes on its **podium**. **Every podium uses the same drawing** (`drawPodium`): a cream stone column with a top plate and a **star-shaped slot rimmed in its own color**, so players recognize a podium on sight and know which star it takes. Each podium sits somewhere **only that level's new tool can reach** (plus an older skill), so placing a star means exploring town. It must look out of reach on purpose. Placing it lets Sarah **choose a color** for that corner of town, and **only then** does its stripe of the **rainbow over the plaza** light up (it draws in over about a second). Unlit stripes are faint dashed lines.

| Door | Boss | Star | Podium and how to reach it | Color choice |
|---|---|---|---|---|
| Red (Level 1) | The Blot | **Red Star** | Up the old oak by the lake: Reel pulls Sarah to the gold ring on the rope (stand under it, Q), onto the coop's ridge, then to the ring in the oak's leaves and onto its branch. Far from the dock, so Q there never means "fish". | Flags on the dock |
| Orange (Level 2) | Kiln Burrower | **Orange Star** | On top of the old gray stone kiln chimney in the plaza (where the mug stand was). Dig the red clay mound beside it with Scoop, climb down the hole, come up inside, and wall-jump up the chimney. | Pennants from the Pottery stall to the chimney |

Later stars get their own podiums when those levels are built. The **Handmade Mug** still opens the Master Kiln and then stays in Pockets as a keepsake. The **Fishing License** is no longer handed out. Older saves: any beaten boss gives its star if it isn't placed (`migrateStars`), and a mug that was on the old stand goes back into Pockets.

### What's out
- **Monty / Professor Monochrome is out** of the game, along with any gray-hatted stranger, prophecy or "legendary adventurer" lines.
- **The clay errand is out** (Sarah, 2026-12-28). Placing the Red Star opens the orange door. In 2-1 Sarah visits the Clay Store to ask what turned everything gray. The **Pottery Degree is out** too; the Potter's stall is a shop from the start.

---

## 5. Characters

**Sarah** is the hero: an artist, kind and a little goofy. She painted a **painting** (not a banner) for the contest.

### Buddies
- **Dab:** the paintbrush, cheerful. Townsfolk know him from old stories (he helped paint the town long ago).
- **Nib:** the designer's pencil, brave and pointy.
- **Reel:** the fishing pole, dramatic.
- **Scoop:** the shovel, found in 2-2.

### Town
- **Mrs. Maple:** the neighbor. She has her grandmother's chest and the ladder, gives the reveal and the balloon dog, and sends Sarah to the orange door.
- **Gus:** fixes the elevator to the second floor.
- **Mr. Umber:** knows something; teaches hiding behind crates.
- **Pippa:** a kid.
- **Registrar:** entry fee, the bargaining color quiz ("CMYK girl"), contest entries.
- **Potter Pat:** the festival Clay Corner (Ball of Clay or Lopsided Teapot).
- **Chef Crumb:** cooking.
- **Inka:** Art Supplies; balloons.
- **Lou:** has decorative binoculars; hints at Nib.
- **Brie:** the butter-swan sculptor who chases Sarah.
- **Announcer.**
- **Juniper:** wins the contest.
- **Mr. Biscuits:** the cat judge, stuck in the jungle gym.
- **Prickles:** a spiky creature blocking the stage.
- **Waffles:** the lake dog who wants Dog Food.
- **Quill:** at the library; shows the Great Sketchbook.
- **Nutty Nancy:** a squirrel in a purple party hat who wanders the plaza between the bakery and the library. "Do you want to hear some truths?" Yes: "The password is the password." and "Turkey bacon is made of turkey." (Both are true.)
- **The Whisker Lounge** (speakeasy behind Polly's pet store): a cat on piano, a dog drummer and a goldfish bartender. The **Voice** behind the peephole asks for the password.

### Shops
- **Polly:** pet store.
- **Mr. Tally:** Odds & Ends, buys and sells.
- **Mr. Pocket:** Lost & Found; the Old Sketch.
- **Pixel:** Arcade; the "Stop the Smudge" mini-game.
- **Madame Fizz:** Alchemy; potions.
- **Bouncer** at the Grimy Grotto and the **Bartender** in Undertown.

### Level 1
- **Marina:** hermit crab and Shell Shack owner; trades 3 Seashells for the Shell Shield.

### Chapter 2
- **2-1:** the **Villager** at her drying rack, and the **Clay Store Shopkeeper**.
- **2-2:** the **Potter** (studio, then she brings Sarah's mug to the Master Kiln) and the **Kiln Clerk**.
- **The Kiln Burrower:** the villain of all of Level 2. It has been chewing through the glaze lines under the kilns, which is why every glaze comes out gray (the drips on the pots). The teapot gang is NOT glazed or controlled by it: they are angry because Sarah breaks their pottery cousins on the way up (Sarah, 2026-12-28, after the drips came off the creatures). It swallows the door home at the end of 2-1 and coughs it back up, with the Pottery Degree, when it's beaten in 2-3.

### Creatures

| Creature | Where | How to beat it | XP |
|---|---|---|---|
| Smudge | Town, ink drips | Stomp or jab | 1 |
| Prickles | Festival stage | 2 Nib jabs; can't be stomped | 1 |
| Sidecrab | Level 1 | Stomp only when its claws are down | 1 |
| Gull | Coast, canal | Swoops to steal a coin; hit it low to get the coin back | 2 |
| Hermit Smudge | Level 1 | Nib only: jab flips it, jab again beats it. Stomping bounces Sarah off with no damage to either (Sarah, 2026-12-28) | 2 |
| The Blot | Level 1 boss | Jab the tentacles, stomp the head | 10 |
| Clay Creature | 2-1 | Stomp or jab; no flip needed | 2 |
| Teacup | 2-1, 2-2, 2-3 | 2 hits (crack, then break); the gang's teacups take 5. No glaze drips on the creatures themselves (Sarah, 2026-12-28: it looked gross) | 1 |
| Teapot | Gang only | 7 hits | 2 |
| Moving Prickles | 2-2 | 3 hits; spits low fireballs | — |
| Kiln Burrower | 2-3 boss | Dig a pit in its path; strike its head or tail while it's stuck. At half health it roars, then dig out the red clay under two brick pillars and the peg to drop the roof slab and stun it; after that, decoy bumps and rolling clay balls | 12 |

---

## 6. Structure and status

| Area | Status | Notes |
|---|---|---|
| Level 0, Part 1: home and road | Built | |
| Level 0, Part 2: festival | Built | |
| Hub (town after Level 1) | Built | Festival packed away; shops open with interiors |
| Level 1: Watercolor Coast (red door) | Built | Replayable |
| Level 2, Chapter 2-1: Road to the Clay Store (orange door) | Built | |
| Level 2, Chapter 2-2: The Kilns | Built (rebuilt 2026-12-28) | Ends when the mug opens the Master Kiln |
| Level 2, Chapter 2-3: The Master Kiln | Built (new 2026-12-28) | Clay mine, Kiln Flue climb, Burrower boss, door home |
| Yellow, green, blue, purple doors | **Planned, not designed** | Locked: "The doors open in rainbow order." |
| Grimy Grotto, the mysterious gate | Closed on purpose | No plan yet |

### Level 0, Part 1 (home and the road)
1. Bedroom:
   - Wardrobe: Health Potion and Road Chest Key.
   - Easel: take the painting, or leave it.
   - The bed is bouncy.
2. Road:
   - Mailbox letter.
   - Road chest (Turnip).
   - Upward fountain (Designer's Chest Key).
   - Festival Pin on Mrs. Maple's roof.
3. Storm: one flower goes gray and Smudges appear.
4. Bring the ladder from the tree to Mrs. Maple. Climb to her grandmother's chest, which frees **Dab**.
5. Dab restores the gray flower, which gives the **Town Gate Key**. The gate leads to Part 2.

### Level 0, Part 2 (festival)
1. Orchard: the hedge arch is open (the rainbow blocks moved to the 2-3 mine). Then the Registrar: pay, bargain or wear the pin.
2. Festival:
   - Contest entries (optional).
   - Free Mr. Biscuits with butter.
   - Brie's chase.
   - Dab reveals the stairs to **Nib**.
3. **Prickles must be beaten before judging.**
4. Results, the gray flash and the Smudge fight.
5. The reveal and the balloon dog lead to the second floor and the red door.

### Level 1 (Watercolor Coast)
1. Beach:
   - Marina.
   - Dab reveals shells, coins and the Red gem lying on the sand. There's **no digging** in Level 1.
2. Tide Flats.
3. Hidden dock (Dab), then the shipwreck: **Reel**.
4. Fish up the Blue gem.
5. Hoop swings, the mid-air pit hoop, the far-rock pull, the crates with gulls, then the drawbridge.
6. Lighthouse climb:
   - Three colored windows on the climb, always **yellow, red, blue** from the bottom up (Sarah, 2026-12-28). That order is the lamp order. They are in color from the start; no Dab step.
   - The Yellow gem.
7. **The Blot.** Then gems in the lamp in window order lights the coast. A wrong order just pops the gems back out.
8. The Red Star drops in when The Blot is beaten; light the lamp, then ride the beam home.

### Hub
1. Gus's welcome.
2. Mrs. Maple: the orange door plus Inka's clay favor.
3. Optional: Quill's sketchbook.
4. Shops, the lake (Waffles, fishing), Undertown, cooking, the library roof and sky fairy.
5. Placing objects.

### Chapter 2-1
1. Landing with the TO TOWN door, the secret chest and the Villager. Gray glaze drips on most of the pots from here on.
2. Dab sign at the fork, then a peek at the walled chest.
3. Pottery yard with tipping shelves and cracked pots.
4. Narrow passage with clay creatures.
5. Rolling-ball road with shelters. **A bump tunnels under the road** past Sarah (it pops her up if it passes under her feet). It comes back twice more on the way up.
6. Hidden nook (optional): the pot puzzle gives the Soup Recipe.
7. Collection pit, a **Save Block** on the near bank, then the canal ferry (Reel rings), then the far bank: fishing and the Dab staircase.
8. Crumbling uphill route, then the wide landing fight, then the **wall-jump chimney** (walk under the hanging wall, kick up between the two walls), then the uphill delivery lane.
9. **Teapot gang**: revenge for the pots Sarah broke on the way up. Afterwards Dab says they were sticking up for their cousins, and Sarah notes the gray drips on the pots point to the kilns. The fight locks the camera to exactly one screen in front of the store, with a brick pillar and a pink flag at each edge, so the edges of the fight are clear. There's no hiding in this fight.
10. Clay Store: ask what turned everything gray (the kilns, and something big burrowing under them), shopping and a Save Block.
11. The ground shakes, the camera swings back down to the landing, and **the Burrower bursts up and swallows the door home**. The Shopkeeper names it. "Chapter 2-1 complete!" The boarded tunnel past the store (there all chapter; trying it early says it's boarded up) is now broken open and leads into 2-2.

### Chapter 2-2: The Kilns
1. Working Kilns: the Burrower's fresh tunnel runs under the kilns. The cart is tipped and missing a wheel. The **prize wheel**'s Wheel Keeper gives one free spin (coins, an apple, clay, a teacup, or nothing). The wheel's center is drawn as the standard Reel ring (`drawRing3`), so the real answer reads visually: hook it with Reel (a Nib jab also works) and it rolls onto the cart's axle. All cart wheels use `cartWheel()`. Reel rights the cart. The floor before the Freight Tunnels shows paper tears and gives way the first time Sarah walks on it (yard 2150-2520), so the cart over the trestle is the only way on. The cart rolls straight into the Freight Tunnels through an open tunnel mouth.
2. Track forks (Q switches, Reel equipped).
3. Delivery Hall or Abandoned Spur. **Scoop** is in the Spur.
4. Two Door Junction: a red clay patch; Scoop digs a Ball of Clay from it every time. A second red clay patch at 1640 digs down into a hole to the Clay Diggings (potters only: needs the mug).
5. Pottery studio: Step 1 shape the mug on the wheel, Step 2 trim the foot and pick a handle, Step 3 put it in the little kiln. The mug only appears on the bench after shaping, and the Potter hands it over at the Master Kiln. The studio's service passage to the gallery wears a padlock until the mug is made.
6. Staff freight line, Clay Diggings (the crawl squeeze with the Breakfast Plate Recipe; a cart rolls through it with Sarah ducking). Two red clay patches hide supplies.
7. **Gray Glaze Gallery:** framed paintings under running gray glaze; two feed pipes pour slippery gray puddles on the floor. Hook the red valve wheel (gold Reel ring) to shut feed A, and the chain at the far end to shut feed B; each feed's puddles dry up and the glaze slides off the paintings. Three crossings, each with **two swing rings**: swing, grab the second ring at speed, let go at the right moment. The torn floor gives way under anyone who walks on it.
   - Falling in drops Sarah into a fight below. Drop 1: two cups and a big gang cup. Drop 2: two small teapots (3 hits) and a big gang teapot. Drop 3: the whole teapot gang (big teapot and two big cups), steam vents with a warning puff, the 2-1 hill's rolling clay balls (same speed and timing) and three platforms as safe spots. Beating the gang stops the balls and the vents. Each win: the camera pans to a trampoline dropping in, and it bounces Sarah back up.
8. **The Master Kiln:** a Save Block, and the Potter is waiting with the fired mug. The round door has a mug-shaped hollow and a padlock; showing it the mug drops the padlock and opens it. Chapter 2-3 starts.

### Chapter 2-3: The Master Kiln
1. **Clay Mine surface:** a big rock wall blocks the way. The only way on is down: Scoop digs the red clay patch by the entrance.
2. **The mine:** three earth floors stacked over a bottom tunnel, each with one red clay plug to dig down through, cups and teapots on each floor, a supply patch at the bottom, a ladder back up to the surface by the entrance. The Burrower hunts Sarah through it: a moving bump follows her along the floor she stands on, stops under her, rumbles, and bites up (1 health). A cracked gray stone in the second floor can't be dug; lure the bite under it to break it (15 coins, Health Potion). At the bottom the lift is missing: Dab reveals a rainbow on the faded sign, and bumping the six color blocks into rainbow order makes the lift appear and switch on. On the bottom floor the bump only patrols, so the blocks stay fair.
3. **The Kiln Flue** (vertical climb, Save Block at the bottom): tipping shelves, cracked planks, a wall-jump chimney, more tipping shelves, the exit opening at the top. No painted door on the wall.
4. Burrower's Approach: Save Block and a sign. No exits back to 2-2.
5. **The Kiln Burrower** (6 hits). Both doors padlock until it's beaten. The arena floor is red clay.
   - Phase 1: it tunnels toward Sarah as a moving bump and bites up where she stands. Scoop digs a pit (up to 3) in its path; when it crosses one it's stuck. Strike its head or tail (Scoop or Nib). Three times.
   - Half health: it bursts up and roars (screen shakes), then climbs onto a brick roof slab held up by two brick pillars and a chain tied to a red clay peg. It throws fire and rolling clay balls in turn. Dig down into the red clay footing beside each pillar until it tips, then wall-jump up the chimney and dig down through the peg set in the ledge.
   - The slab crashes down and **stuns** it (it can't kill it). Strike head or tail while it's dazed to finish it.
   - If it gets back up, it's angry: two decoy bumps roam the floor (only the real one shows the yellow tail tip) and it throws rolling clay balls.
6. It coughs up the **Folded Door**. The padlocks drop. The camera pans to the open floor left of the slab (x 760), where the Folded Door unfolds as the level end: one Space press goes home. There is no door on the right of the arena. The diggable arena floor is plain red clay; the pillars, slab and chimney walls are gray stone, so nothing red there is undiggable. (The old Door Storeroom room is kept only so older saves made there still work.)
7. Back in town: the Undertown fossil with Scoop on Q (gives the Dino Bone for the barn errand), the Potter's clay shop, and the Orange Star's podium (it unlocks the yellow door's padlock reason).

---

## 7. Divergent paths (choices, optional routes, order freedom)

### Choices that change what happens

| Where | Choice | Outcome |
|---|---|---|
| Bedroom easel | **Take it with me** / Leave it here | Taking it gives *Sarah's Painting*, which can be entered in the contest. If she registers without it, she realizes she left it home, and she can run back for it at any time before judging. |
| Registrar, entry | Pay 5 coins / Try bargaining / I'll put my pin on | Pin worn: free entry. Bargaining: guessing **Cyan** gets in free (works once); any other color means paying. |
| Registrar, contest | Enter my painting / Enter my clay piece / Nothing | Either entry, both or neither, in any order, until judging. Entering anything earns the 20-coin "for trying" award. The results text names what was entered. |
| Potter Pat (Clay Corner) | Ball of Clay / Lopsided Teapot / cancel | Which clay entry Sarah holds. |
| Brie's chase, when caught | "Sorry." / "It was for a good cause!" / "What butter?" | "Sorry." ends the chase. Refusing twice earns a buttery slap. |
| 2-1 Villager | Ask in any order: the store, strange things, what she's drying, anything fun | "Anything fun" points to the secret chest. "What are you drying" opens her shop window. |
| **Teapot gang** | Answer chain (see below) | Fight now, or postpone the fight until after the Clay Store. |
| Clay Store | Ask questions / buy for myself / collect the order / come back later | Leaving without the order does not advance the story. Leaving with it triggers the ending, or the postponed fight first. |
| Placing stars (hub) | Three colors each | Flag color on the lake dock, pennant color in the plaza. Cosmetic, saved; lights that star's rainbow stripe. |
| Quill | Look at the Sketchbook: yes / no | Optional view of which pages are back in color. |
| 2-2 Visitors / Staff | Either door | Visitors is a dead end that returns to the junction. Telling the clerk about the lost door gives a studio shortcut. Staff leads on. |
| 2-2 mug | Round / Heart / Crooked handle | Cosmetic. Kept on the mug and mentioned when used. |
| 2-2 end | Go home / Visit the studio / Keep exploring | Order freedom before leaving. |

**The teapot gang answer chain**
1. "That wasn't me!" or "Who's asking?" (which asks again), or "Yes, it was me. Sorry!", which means fight now.
2. "Nope. Not me." or "Okay, okay. It was me.", which means fight now.
3. "Then WHO was it?!" Answering **"It was the person at the beginning of the floor!"** sends them off to question the Villager. The fight then happens after Sarah leaves the Clay Store with the order, before the ending. Answering "It was me." means fight now.

### The barn errand (Sarah, 2026-12-28)
Tracked in Pockets → Hints as "Errand: the barn" once Sarah has fed Waffles.
1. **Visible early:** past the ladder tree on the first road there's a red barn with a locked door ("Locked.") and a turkey in a pen. The turkey doesn't talk (Sarah, 2026-12-28): players find the key through Waffles's quest.
2. **Hub (after Level 1):** buy Dog Food from Polly and give it to **Waffles** at the lake coop. He gives 3 Fresh Eggs and asks for a giant bone.
3. **After Level 2 (with Scoop):** dig the Undertown dinosaur fossil. It gives the Dinosaur Fossil keepsake, 30 coins and the **Dino Bone**.
4. Give Waffles the bone (only after the dog food: "dinner before dessert"). He unlocks the barn.
5. **Inside the barn:** chickens, hay, seeds and farm tools. It's a teaser for farming (not built yet).

### Removed 2026-12-28 (Sarah)
- **Pottery Degree** and the **clay errand** (Clay Order, Inka's 15 coins) are gone, like the Fishing License. Old saves lose those items.
- The Red Star opens the orange door; the Orange Star's podium is the yellow door's lock reason.
- Admin cheat **Back in town after Level 2** gives Scoop and the mug only (no Dog Food; you buy it from Polly).
- Level 1 ending order: The Blot is beaten, the gems go in the lamp, the lamp lights, the Red Star comes down the beam, then the beam takes Sarah home.
- Mrs. Maple's festival finale is five short lines: the designer died this morning, the paintbrush and pencil chose Sarah, six gates upstairs, a star for each, and a balloon because the elevator isn't done.
- Finished rainbow doors look like they did before (their own color, no sign, no sparkle dots inside).
- The chest, key and Dab in Part 1 belonged to the town's designer, not Grandma ("Designer's Chest Key"; old saves carry it over).
- No bottom-of-screen messages that tell the player how to solve something.

### Optional areas and secrets
**Level 0**
- Festival Pin on Mrs. Maple's roof.
- Coins from the flower and from the lakeside tree.
- The hole down into **Undertown** (Town Map, shops, the fossil).
- Library roof chest, then sky clouds, then the one-time fairy (+5 max health).
- Arcade mini-game.
- Cooking: Health Potion, Cheese, Soup once the Soup Recipe is found, and Breakfast Plate once its recipe is found (needs Turkey Bacon, which comes with farming later).

**Level 1**
- Shell Shield trade.
- Fishing for rare fish.
- Hidden treasure on the Tide Flats.

**2-1**
- Secret chest left of the landing.
- The hidden nook pot puzzle.
- The upper row of tipping shelves.

**2-2**
- **Breakfast Plate Recipe:** in The Clay Diggings, right after you come in, a low squeeze runs under a boulder. The recipe card glows inside the gap, so you can see it from the floor. Crawl in (hold Down and walk) to take it. You can't stand up inside; you can also hop on top of the boulder and walk past.
- Coins under the canal steps.
- Canal fishing.

**2-2 and 2-3**
- Return-track loops to try the other branch.
- Supply pockets in the mine.
- Buried caches.
- Coins up the Kiln Flue.

**Town**
- **The Whisker Lounge:** walk past the counter in Polly's pet store and knock on the back door. The password is "thepassword" (spaces and capitals don't matter). Nutty Nancy gives it away if you ask for her truths. Inside: the band, the goldfish bartender, and a chest with 30 coins.

### Order freedom
- Part 2: the contest entries, Mr. Biscuits and the side areas can happen in any order. Prickles must fall before the results.
- Level 1 gems: the Red gem (sand) and the Blue gem (fishing) come before the lighthouse. The Yellow gem is found during the climb. If it's missing, the deck has a drop-down gap back to it.
- Hub: shops, the clay delivery to Inka and placing objects can happen in any order, and Level 1 can be replayed.

---

## 7b. Mechanics: where each starts, comes back and combines

**The mechanics ledger (Sarah, 2026-12-28): keep building, every level.**
- Each new chapter **reuses at least four mechanics** Sarah already knows, in new combinations.
- Each level's new buddy brings **one star mechanic**: introduce it safely, then twist it twice.
- **The boss is mostly the star mechanic**, plus one or two older ones. (The Burrower in 2-3 is a digging fight.)
- When you add or reuse a mechanic, update the table below in the same change.

**Sarah's rule (2026-12-27):** a mechanic is never one-and-done. Introduce it somewhere safe, bring it back where it matters, then combine it with other mechanics so puzzles and action build up, the way Link's Awakening reuses each item. When you add a mechanic, add a row here.

| Mechanic | Introduced (safe) | Comes back | Combined with |
|---|---|---|---|
| Stomp | Level 0 road, Smudges | Every level | Nib jab (Prickles can't be stomped); hanging pots |
| Dab reveal (Q) | Gray flower, bedroom doodle | Nib's stand, the hole sign, Level 1 shells, gem and dock, 2-1 fork sign and staircase | The lighthouse windows (yellow, red, blue, bottom to top) set the lamp order |
| Nib jab | Festival Prickles | Smudge fight, Hermit Smudges, Blot tentacles, 2-1 and 2-2 teacups, teapot gang | Hermit Smudges ignore stomps (Nib only) |
| Reel: swing ring (pendulum, let go with momentum) | Level 1 hoops | Mid-air pit hoop; **2-2 gallery: two rings per crossing** | Pull rings in the same run; torn floors below |
| Reel: pull across | Level 1 far rock | 2-1 canal banks | Ferry ride |
| Reel: pull a mover | Level 1 drawbridge | 2-1 ferry, 2-2 cart (and popping the prize wheel), track switch, glaze chain | Cart forks; gulls on the ferry |
| Fishing | Lake dock | Sea (Blue gem), canal | Bait, cooking |
| Cracked plank (breaks if you stand) | Lighthouse ledges | 2-1 collection pit, uphill route, delivery lane, **shelf drop**, 2-3 Kiln Flue | Tipping shelves (shelf drop) |
| Tipping shelf (swings down if you linger) | 2-1 pottery yard, optional with the floor below | **2-1 shelf drop: a pit crossed only on tipping shelves and a cracked plank** (added 2026-12-27); 2-3 Kiln Flue | Cracked plank; a hanging pot to bump mid-crossing; wall jumps and digging in the flue |
| Hanging pot (bump from below) | 2-1 yard | Shelf drop, uphill route | Tipping shelves (bump it before the shelf drops) |
| Rolling clay balls and shelters | 2-1 delivery road | Uphill delivery lane; **2-2 third gallery drop**; **Burrower throws them** | Crumbling route; platforms as safe spots |
| Slippery gray glaze puddles | **2-2 gallery** (dry up when each pipe is shut) | **Burrower arena** (dry when it's beaten) | Steam vents (slide into one); boss dodging |
| Torn floor gives way | 2-2 yard before the Freight Tunnels | 2-2 gallery crossings (fall into a fight) | Swing rings |
| Gulls steal coins | Level 1 crates | 2-1 canal | Ferry ride |
| Color or order puzzle | Registrar color quiz | Lighthouse gem order, 2-1 nook pots | Dab coloring |
| Digging down into red clay (Scoop, Q) | 2-2 junction red clay patch | 2-2 hole to the Diggings, supply patches, **2-3 mine plugs**, **Burrower boss: pits, pillar footings, peg**, Undertown fossil | Wall jumps; boss fight |
| Wall jump (Up against a wall in the air) | **2-1 chimney** before the delivery lane (added 2026-12-28) | 2-3 Kiln Flue chimney | **Boss: chimney up to the slab's peg** while dodging fireballs |
| Bump/burrow from below (the Burrower's bump) | 2-1 road: harmless, pops Sarah up | 2-1 ending: it swallows the door | **Boss phase 1:** follow the bump, dig a pit in its path |
| Order puzzle: bump blocks | **Clay Mine rainbow blocks** (moved from the orchard 2026-12-28; hint: Dab-revealed rainbow sign; they bring the lift) | | Dab reveal; next: a later level could mix colors |
| Use a thing the "wrong" way | **2-2 prize wheel:** knock it off with Nib or Reel to fix the cart (added 2026-12-28) | | Reel pull a mover (the cart) |
| Secret password | **Pet store back door** (added 2026-12-28; Nutty Nancy gives it) | | Talking to townsfolk |
| Hide behind crates (Down) | Brie's chase | **One-off so far.** Not in the teapot gang fight (Sarah: no hiding there). Still on the ideas list for a later level. | |
| Crawl through low gaps (Down) | 2-1 nook passage | **2-2 Clay Diggings squeeze** with the Breakfast Plate Recipe visible inside (added 2026-12-27) | A low gap under a boulder you could also climb over; next: crawl under a hazard (vents, rolling balls) |
| Save Block before a hard part | Every level | 2-1 near canal bank (added 2026-12-27); **always right before every boss room** | |
| Picture hints (no sentences) | Level 1 Dab sign | 2-2 cart (↓ leave, ↑ jump, ←/→) and mine (←↑→ walk and jump, Q = dig down into red clay) | |
| Balloon (higher jump) | Inka's stand | Library roof and sky clouds | |
| Errand chains (give X, get Y) | Waffles: dog food for eggs | **Barn errand:** dog food, then the Dino Bone dug from the Undertown fossil with Scoop, then Waffles opens the barn (added 2026-12-28) | Scoop digging; farming later |

## 8. Systems glossary (code names)

**State and progress**
- Level numbers in code: 1 = Level 0 Part 1, 2 = Part 2 and hub, 3 = Level 1, 4 = Chapter 2-1, 5 = Chapters 2-2 and 2-3 (one engine, `KROOMS`; `l5.flags.ch23` marks 2-3). Kiln rooms can have `blocks` (solid, `wall:1` allows wall kicks), `plugs` (soft clay Scoop digs), plats with `{tip:1}` or `{crack:1}`, `coins`, `top` (vertical camera) and `exitAt` (a raised exit door).
- State objects are `l2`, `l3`, `l4`, `l5`. Saves come from `saveGame` / `applySave`.

**Dialogue and interaction**
- `start(pages, done)` with each page as `[speaker, text, choices?, onPick?]`.
- Interactions: per-scene `…Interact()` functions return `[label, fn]`.

**Shops and placed objects**
- Shops: `openTrade`, `openVendor`, `VENDORS`, `TALLY_STOCK`, `CLAY_STOCK`, `SELL`, crafting `CRAFT_RECIPES`.
- Stars: `STAR_PODIUMS`, `drawPodium`, `starCeremony`, `l2.stars`, `TOWN_RINGS` (lake rings), `CHIMNEY` (plaza wall-jump). Old `l2.town` saves are migrated by `migrateStars`.
- `worldFadeAmount()` now covers only the gray flash after judging.

**Testing**
- Cheats are behind password **Test1**, in the "Admin Cheats Only" panel. `window.__game` exposes test hooks.

---

## 9. Open questions (ask Sarah; don't invent)

1. **Doors 3 to 6** (yellow, green, blue, purple): themes, buddies, skills and objects are all undecided.
2. **What happens after all six doors** (becoming the designer, the ending) is undecided.
3. **Level 2** was rebuilt as three chapters (2026-12-28, her approved plan). Pacing and difficulty of the Kiln Flue and the new Burrower fight wait on her playtest. The Deep Cart Line and Freight Store rooms from the old draft are no longer on the main path.
4. **The Grimy Grotto and the mysterious gate** have no plans yet.
5. **The gray flash after judging:** she suggested it. Confirm she's happy that it's the only time the town goes gray.
6. **Farming** (planned, Sarah 2026-12-27/28): the barn past the ladder tree is built and can be opened (see the barn errand), but farming itself isn't. Still open: what grows, how Scoop tills the field, and how Turkey Bacon is made (Gobble the turkey is a friend, so probably not from him).
7. **The contest entry window:** can the painting still be fetched from home after the judging has started? It currently can't, because entries close at the results.
