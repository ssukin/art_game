# Sarah and the Fading World: Story and Handoff Notes

This file gives an AI (or a person) picking up the project everything needed to keep working on it: the plot, what's built, how the code is organized, and how Sarah (the game's creator) likes to work. The player-facing walkthrough is in `README.md`. **`GAME_GUIDE.md` is the design source of truth** (gameplay rules, style guide, story, characters, branching paths, open questions). If this file disagrees with it, the guide wins.

---

## 1. How Sarah likes to work (read this first)

- **Don't change the game until she says to.** If she asks for suggestions, ideas or a brainstorm, only suggest. Build only when she clearly asks ("start build", "add …", "make it so …").
- **Never publish to GitHub unless she specifically says to** (her rule, 2026-12-27). That means no push to any branch, no PR and no merge. Edit the local copy in her Game folder. What is on GitHub `main` is the baseline.
- **Only send emails when she specifically asks.**
- **Test every change** in a real browser (Playwright) before handing it over, and look at screenshots.
- **Save to her local folder for testing:** `C:\Users\sarah\OneDrive\Documents\ChatGPT\Game`. Her test link is `file:///C:/Users/sarah/OneDrive/Documents/ChatGPT/Game/index.html`. After saving, check the file sizes in the folder match.
- **Keep ideas simple.** She dislikes over-built plot ideas and invented lore. Don't add new story facts that she hasn't agreed to. When unsure, ask.
- She plays the game and reports specific fixes. Make exactly those, don't redesign around them.
- Avoid narration and bottom-screen messages that describe actions already visible in the animation (for example, the balloon dog lifting Sarah or slipping loose).
- Update `README.md` whenever gameplay changes.

---

## 2. The project

- **Repo:** `ssukin/art_game` on GitHub. GitHub Pages serves `main`. Nothing is published unless Sarah specifically asks. Branch `claude/project-thread-eqpv2o` holds the restore and art passes (pushed with Sarah's OK on 2026-12-27, not merged into `main`). Work after that stays local until she says to push.
- **Files:** the whole game is one file, `index.html` (canvas + plain JavaScript, no libraries, no image files). `README.md` is the player guide. `movement_test.html` is an old prototype kept for reference.
- **Look:** inspired by Super Paper Mario (paper cut-out characters, cardstock scenery, comic speech bubbles, gentle jokes). **No Nintendo characters or IP.**
- **Canvas:** 960×540. Ground line `G=440`.

---

## 3. Story (what's decided)

Rebuilt on 2026-12-27 from Sarah's plan. **Professor Monochrome / Monty is out of the game entirely**, along with the "legendary adventurer" and prophecy lines.

- The world is one big **sketchbook**, and every place is a page. Somebody drew the whole town: the **designer**. Who the designer was does not matter, and it is **not Grandma**. Don't add a backstory.
- **Festival morning (Part 1) is unchanged:** the sky tears, one flower goes gray, Sarah finds **Dab** (a paintbrush who helped paint the town long ago) in Mrs. Maple's grandmother's chest.
- That tear is the moment the designer passed away. Without a designer, the color fades. When the designer died, a new **second floor** with **six rainbow doors** (red, orange, yellow, green, blue, purple) appeared above the festival. Each door is a trial. Whoever finishes all six becomes the new designer.
- **Nib** is the designer's pencil. He fell from the sky and waited for one person. Finding Nib is the sign Sarah was chosen (like The Giver).
- **Hints before the reveal:** Gus says the floor above the elevator wasn't there yesterday (and later, that there are six doors up there). When Dab pops out of the chest, Mrs. Maple says her grandmother always said it would open on the day the town needed it: "After the festival, dear." Mr. Umber says "today of all days" and won't explain.
- **The reveal (after judging):** Juniper wins with "Our Town, in Color". KRAKA-THOOM, the whole festival flashes gray while Smudges soak up the color. Beating them brings the color back. Mrs. Maple explains the designer, the fading and the doors, then ties the balloon dog to Sarah's backpack. No door falls from the sky and there is no gloved hand or key; the red door is simply there and opens after Mrs. Maple's talk.
- **(Replaced 2026-12-28 by Rainbow Stars: each full level's boss drops a star in its color; it goes on a matching podium in town that only the new skill can reach; placing it picks that corner's color and lights its rainbow stripe over the plaza. See GAME_GUIDE.md "Rainbow Stars". The old object notes below are history.)** Each door gave a buddy + a skill + an object to place in town. Objects carry a picture clue of where they go (not written directions). Placing one lets Sarah choose a color for that spot, and that spot of town shows its new color. The town itself is always in full color (Sarah, 2026-12-26); `worldFadeAmount` now covers only the gray flash after judging.
  - Red (Level 1): Reel, fishing/ring hooking, **Fishing License** (picture of a lake dock) → frame on the lake's fishing dock; she picks the flag color.
  - Orange (Level 2): Scoop, digging, **Handmade Mug** (picture of a striped stand) → stand between Odds & Ends and Chef Crumb's kitchen; she picks the awning color. Sarah confirmed the mug, not a pot, on 2026-12-27.
- **No clay errand and no Pottery Degree** (removed 2026-12-28). Placing the Red Star opens the orange door. Mrs. Maple's festival finale: the designer died this morning, the paintbrush and pencil chose Sarah, six gates upstairs, a star for each.
- **Level 2 story (decided 2026-12-28):** the Kiln Burrower has been chewing through the glaze lines under the kilns, so every glaze comes out gray (the drips on the pots). The teapot gang wants revenge for the pots Sarah broke; the glaze has nothing to do with them. 2-1 shows the drips and a bump moving under the road; at the end the Burrower bursts up and swallows the door home. 2-2 follows its tunnel; the mug opens the Master Kiln. 2-3 is the mine, the Kiln Flue climb and the boss, which coughs up the door and the Pottery Degree. Full structure: GAME_GUIDE.md section 6.
- **Ring rules for Reel** (said by Reel in Level 1): ring overhead = swing; ring across a gap (rock or far bank, also from a boat) = pull yourself over; ring on something that moves (boat, cart, drawbridge) = it comes to you.
- **The Great Sketchbook** (Quill, optional) shows which pages are back in color.

---

## 4. Game structure (hub and spokes)

- **Level 0 = the town (the hub).**
  - **Part 1: Home and the road.** Bedroom → road → storm, a gray crying flower, Smudges → Mrs. Maple's house → free **Dab** from Grandma's chest → restore the flower → Town Gate Key → gate.
  - **Part 2: The Festival.** Orchard + registration → festival → optional art contest (make a **Ball of Clay** or **Lopsided Teapot** at Potter Pat's **Clay Corner**) → free **Mr. Biscuits** from the jungle gym with butter → Brie's chase → find **Nib** (pencil buddy, Q jabs) → beat **Prickles** → contest results (Juniper's "Our Town, in Color") → gray flash and Smudge fight → Mrs. Maple's reveal and **balloon dog** floats Sarah up to the **second floor** → the red door.
  - Side areas: the lake (Waffles the dog, fishing), the hole into **Undertown** (bar, Grimy Grotto, shops, a dinosaur fossil stuck in the dirt, a sewer tunnel), Chef Crumb's recipes, Inka's balloons, the library roof chest and sky clouds with a fairy.
- **Second floor:** a long sky walkway with 6 door slots, `DOOR_SLOTS=[3380,3000,2620,2240,1860,1480]`. Gus's elevator is at the left end.
- **Level 1 = the Watercolor Coast** (door 1, right end).
  - **1-1 Beach:** Marina the hermit crab (trades 3 Seashells for the Shell Shield, blocks 2 hits), digging with Dab (Heart Necklace = **Red gem**), Tide Flats, hidden dock painted back with Dab, shipwreck chest = **Reel** (fishing-pole buddy), fish until you hook the **Blue gem**.
  - **1-2 Gray Lighthouse:** vertical climb, moving and crumbling platforms, ink drips, hidden **Yellow gem**, boss **The Blot** (giant ink squid). Light the lamp with Red, Yellow and Blue to restore the coast.
  - The lamp's beam points home. Dab explains that a whole page shines its light back through its door like a bookmark. Sarah rides the beam home.
  - **Replayable** from its door: no boss, gems already in place, ride the beam home at the top.
- **Back in town after Level 1:**
  - The beam drops Sarah out the page door. Gus's fixed elevator brings her to the ground floor. Gus explains the festival is over and some shops have reopened.
  - The festival is packed away (stage, sculptures, registration, bunting, Clay Corner booth). **Chef Crumb's Kitchen and Inka's Art Supplies stay open.** Mr. Biscuits sits outside the pet store. Closed shops say **ON VACATION**.
  - **Open shops have interiors** (walk in, talk to the keeper behind the counter): Paws & Claws (Polly: Dog Food, Bait), Odds & Ends (Mr. Tally: buys almost any non-key item), Lost & Found (Mr. Pocket: Old Sketch), Arcade (Pixel: "Stop the Smudge" mini-game), Alchemy (Madame Fizz: fish + seashell → Health Potion).
  - **Gus** gives the welcome-home speech (festival over, shops reopened, take the new fishing pole to the lake). Then **Mrs. Maple** points Sarah at the orange door and asks the small clay favor (`l2.clayErrand`). Quill and the sketchbook are optional.
- **Orange door** (door 2) is unlocked once Level 1 is done and leads to Chapter 2-1 once Mrs. Maple has talked to Sarah. Yellow to purple are faded and padlocked. Doors are drawn by `drawRainbowDoor` (state 0 faded/locked, 1 bright, 2 open).
  - Still closed on purpose: Grimy Grotto and the mysterious gate. Orchard, lake, and ladder trees can now be shaken for Apples, Branches, Smudges, or nothing.

---

## 5. Systems

- **Buddies:** Dab (Q reveals hidden doodles and paints things back), Nib (Q jabs), Reel (fishing). E swaps.
- **XP and levels:** creatures give XP; on level up the game freezes with confetti, +5 max health and a full heal. A **Journal** tab tracks creatures.
- **Fishing:** lake has Lake Perch / Sunfish / Catfish / Golden Koi; sea has Sea Perch / Sea Bass / Pufferfish / Swordfish. **Bait** (Polly, 3 for 5 coins) makes bites faster and rare fish likelier.
- **Buying and selling:** Mr. Tally at Odds & Ends first offers Buy, Sell, or Leave. Separate inventory windows show stock or Sarah's sellable items, quantities, unit prices, totals, and coins. Back returns to his question; Leave/Escape closes without trading. The shop stocks Health Potions, Turnips, Butter Pats, and Cheese Wedges. Prices are listed in the README. Every other seller (Polly, Inka, the 2-1 villager, the Clay Store) uses the same window through `openVendor` / `VENDORS`; only Mr. Tally buys.
- **Saving:** only at **Save Blocks** (Sarah's choice; no autosave). Saved to the browser (localStorage key `sarah-fading-world-save-v1`). On reload: Continue / New Game. Continue puts you at the last Save Block. **Download save / Load save file** buttons back up to a `.json` file.
- **Inventory ("Pockets"):** Items, Key Items, Buddy, Journal, Hints. Opening it freezes the world. Every tab has a clickable X. The Journal enemy cards are clipped to a scrollable viewport, with wheel, keyboard, and scrollbar controls.
- **Cooking and potions:** Chef Crumb and Madame Fizz use the shared trade overlay in crafting mode. All recipes and Can make filters show learned/unlearned recipes, ingredients held/needed, outputs, and quantities. Recipes are permanent Key Items; they are checked for knowledge but never shown as ingredient checklist rows or consumed. Chef uses learned recipes; Fizz offers explicit fish + shell or fish + coins recipes, with a fish selector. Back/Close/Escape never consume materials. See `CRAFT_RECIPES`, `openCraft`, and `drawCraft` in `index.html`.
- **Tree shaking:** Shaking is always allowed, from the start of the game (Sarah, 2026-12-28). Space at orchard trees, the lakeside tree, or the ladder tree shakes them; taking the ladder shakes the ladder tree too. The first shake drops exactly 2 Apples (eat for 2 health; sell for 2 coins), plus a Branch with 25% probability. Later shakes: 50% Branch (sell for 1 coin), 10% falling Smudge (stomp/Nib), 40% nothing. Harvest state is saved as `treeHarvested`, and fruit disappears visually. Tree Smudges use a separate saved `treeFoes` list so restoring the flower does not erase them.
- **Admin cheats:** a collapsed "Admin Cheats Only" panel under the game with jump-to buttons for testing (Level 0 parts, hub, Level 1 sections, shop, clear save, coins, level up).

---

## 6. Level 2

### Level 1 (Chapter 1) hoops (added 2026-11-24, Sarah's idea)
Past the shipwreck, the old rock run was replaced by Reel hoops on poles (same look as the 2-1 ferry hoops). A gray sign on the last rock is revealed by Dab as a picture-only hint, with no other written hints. There are 3 swing hoops over open sea (Q hooks one and Sarah swings; Q again hooks the next; Up leaps off, Down drops), then a swing hoop over an unjumpable pit that can only be hooked in mid-air. After that (2026-12-27): a ring on a far rock pulls Sarah across the sea (`PULL_RINGS`, a mooring post pulls her back), floating crates with two gulls, a Save Block, then a drawbridge pulled down by its ring (`BRIDGE3`, `l3.bridgeDown`). Lighthouse door x=9300, beach width 9420. Dab reveals shells/coins/the Heart Necklace lying on the sand and Sarah walks over them (no digging). Three gray windows in the lighthouse (`WIN3`) are colored by Dab; their bottom-to-top order (`l3.winOrder`, random per game) is the lamp order. Wrong order: lamp sputters, gems pop back, no damage. The coast is sunset and coral. Cheats: "L1: swing hoops", "L1: rock pull, crates and gulls", "L1: drawbridge".

### Chapter 2-1: The Road to the Clay Store (built)

Built from Sarah's `walkthrough.docx` (in her local Game folder). Summary: landing with the return door (TO TOWN) → secret chest to the left (20 coins + Health Potion) → villager (dialogue choices: clay and gray-glaze hint, and one answer points left past the door to the secret chest) → faded sign at the fork (Dab) → peek at a walled-off chest → pottery yard (two rows of tipping shelves, cracked pots you stomp or head-bump) → narrow passage with clay creatures (stomp or jab) and crumbling ledges → downhill rolling clay road with shelter platforms → hidden nook (crawl under the footprint shelter; Dab colors a picture of three pots; swap the pots on the low table to match it and doodle stairs appear; 10 coins + Bait ×3) → collection pit crossed on cracked planks → canal ferry (Reel hooks the ferry's ring to call it; from the ferry, Reel hooks the ring on a rock on the other bank to pull across; works both ways; gulls swoop during the crossing) → far bank (fishing dock with canal fish, coins under the canal-side steps, faded staircase restored by Dab) → upper village climb over a pit on crumbling slabs → wide landing fight → uphill delivery lane (balls roll toward Sarah) → teapot gang (revenge for the broken pots; dialogue choices; most answers fight now, but deny twice and blame the person at the beginning of the floor and the fight comes after the store and ends 2-1; Teapot 7 hits, Teacups 5 each) → courtyard → Clay Store (dialogue choices with the Shopkeeper, Clay Order key item) → the return door fades to gray with the page, seen in a "far below" inset → shopkeeper says the gray started at the kilns → "Chapter 2-1 complete!". Sarah stays in 2-1 afterward; the marked draft door past the kilns now leads into a playable Chapter 2-2 prototype.

- Sarah's decisions: Nib only jabs unless a creature's spec says it flips (clay creatures do NOT need flipping, per her 2026-11-24 change); teacup and teapot monsters take 2 hits (crack, then break), the gang's big teapot 7 and its teacups 5; no shovel yet; the left chest has 20 coins.
- Sarah's playtest changes (2026-11-24): fewer signs, and sign text must fit its board; less explaining of what to do in each section (especially the delivery road); dialogue choices with the Shopkeeper; (the gray-hatted stranger was later removed with Monty); the ferry is crossed by hooking a hoop on the far bank, both ways; gulls like Chapter 1's during the ferry; **only save at Save Blocks** (outdoor respawn checkpoints do not save; the Clay Store now has a Save Block); more and longer cracking/falling platform sections.
- The Lost & Found **Old Sketch** is now the town's first plan with Dab doodled in the corner (no names).
- **Pots and soup:** both the villager and Clay Store seller offer personal clay/pot purchases and explain five-use Pots. The hidden pottery-nook chest gives a Soup Recipe (older opened chests allow a recipe-only pickup). Chef Crumb makes Soup from 1 selected fish + 1 Turnip + 1 Pot use; eating Soup restores 5 health. Pot wear is tracked per pot in `potUses`, saved at the top level of the save object. `addItem`, `useOne`, and `removeItem` handle Pot durability. The fifth serving removes the worn-out pot. Personal purchases do not collect the prepaid Clay Order.
- **Clay Store flow and saves:** collecting the prepaid order leaves Sarah inside. She can shop, save without healing, and manually use the EXIT door. Leaving without the order does not advance the story. Leaving with it starts the fading scene if the gang was beaten already; the deferred branch first runs the returning-gang dialogue and fight, then the fading scene, then completion. Preserve all three returning-gang response choices. The store Save Block records `cp.shop` through `checkpointShop`; `restoreShop` restores the interior and NPC when loading or returning to a shop checkpoint.
- Level 2 was rebuilt as Chapters 2-1, 2-2 and 2-3 on 2026-12-28 (her approved plan). The 2-2 notes below describe the older draft and are kept for history; GAME_GUIDE.md is current.
- Chapter 2-1 updates: asking the villager what she is drying opens her pop-up shop window (Ball of Clay, Pot). Rolling clay no longer announces itself with a rumble toast. Down/S at the low passage enters or exits without Space. Regular pottery enemies show health after damage; the teapot gang shows health from the start. Every successful pottery-enemy hit gives a brief flash and reverses its movement instead of pausing it. Boss walking goals and airborne teacup velocity reverse too.

### Chapter 2-2: kilns and tunnels (local development draft)

Sarah authorized building a version for playtesting. The detailed walkthrough is in README.md. Entry is through the marked door after 2-1, with an explicit development warning and Proceed/Stay options. The chapter is longer than 2-1, with teacups throughout and two moving Prickle patrols.

The current draft uses the fading's gray-glazed tiles to cover drawings: buddy puzzles → rideable cart and branching track → visitors/staff door choices and conversation shortcut → Scoop’s toolbox discovery → clay-gated pottery studio → required mug pulling/trimming on a round pottery wheel → diggable cave walls and caches → stop two glaze feeds → second cart line → burrowing worm → recover the folded door and return home. The worm takes shovel damage only on its tail, has warning tells, biting jaws and hard digging legs, and raises moving rails to ride every third cycle. Mug height, trimming score and handle are retained. There is no board-shape selection. The first clay lump is free. Fire the mug while exploring, then collect it. The shovel also uncovers the Undertown fossil.

These are draft design choices for feedback, not finalized chapter canon. No bat creatures or vacuum mechanic were added. No festival pottery entry is required to progress. New drawing and gameplay remain inside the single HTML file.

---

## 7. Code map (index.html)

- **Drawing helpers:** `cut(build, fill, opts)` paper shapes; `sprite(cx, footY, w, h, draw, opts)`; `npc(name, x, face, dy)`; `LOOKS` (character looks); `NPC_X` / `SCENE_NPCS` (speech bubble positions); `iconArt(name)` item icons; `shopFront(...)`, `booth(...)`.
- **Dialogue:** `start(pages, done)`; each page is `[speaker, text, choices?, onPick?]`.
- **Inventory:** `addItem`, `useOne`, `removeItem`, `has`, `count`; item text in `INFO`; `KEY_ITEMS`.
- **Scenes:** `scene` = bedroom, resident, outside, orchard, festival, lake, under, shop, beach, lighthouse. `goScene(name, x, y)`. Interactions are in `getInteract()` → per-scene `…Interact()` functions returning `[label, fn]`.
- **Levels:** `level` is 1 = Level 0 Part 1, 2 = Level 0 Part 2 / hub, 3 = Level 1, 4 = Level 2 (Chapter 2-1), 5 = Chapter 2-2 draft. State objects: `l2` (festival + hub, `l2.hub`, `l2.hubStep` 0–3) and `l3` (coast).
- **Hub module** (search "HUB — coming home"): `returnHome()`, `hubInteract()`, Mrs. Maple, Quill/sketchbook, shops, arcade mini-game, cheats.
- **Chapter 2-1 module** (search "CHAPTER 2-1"): scene `clay` (the long village page) and `nook`. The ground there has slopes and cliffs, so it comes from `CL_FLOOR` / `floorAt(x)` instead of `G`, with gaps in `CL_GAPS`. Platforms `CL_PLATS`, pots `CL_POTS`, coins `CL_COINS`, creatures `CL_FOES`, clay-ball chutes `CL_SPAWN`, state `l4` (saved via `CL_KEEP`). The Clay Store interior reuses the shop system (`SHOPS.clay`).
- **Chapter 2-2 module** (search "CHAPTER 2-2 — DEVELOPMENT DRAFT"): scene `kiln`, room data `KROOMS`, persistent `l5`, runtime `kr`. `kilnEnter`, `kilnInteract`, `updateKiln`, `drawKiln`, shovel/digging and mug helpers; `updateWorm` / `shovelWorm`. Saves add `l5` and `cp.kilnRoom`, while older saves receive defaults. Inventory pages display new keepsakes beyond slot 12.
- **Shops module** (search "shop interiors"): `SHOPS`, `enterShop`, `shopInteract`, `drawShop`.
- **Fish/bait/store/saving module** (search "FISH TYPES, BAIT"): `FISH`, `rollFish`, `SELL`, `tally()`, `saveGame`, `applySave`, title menu, download/upload.
- **Checkpoints:** `checkpoint` (x), `checkpointY`, `checkpointScene`; R returns there.
- **Death (Sarah's rule, 2026-11-24):** at 0 health every death path calls `crumple()`, which shows a "Sarah crumpled up!" card and then `applySave(readSave())`, so you go back to the last Save Block save. Checkpoints are only for R and falls.
- **Overlays that freeze the game:** `lvlUp`, `mini` (arcade), `book` (sketchbook), `titleMenu`, inventory.
- **Test hooks:** `window.__game` (getters for state plus helpers like `tele(x, scene)`, `teleY(x, y)`, `returnHome`, `saveGame`). Cheat panel must be opened in tests: `document.querySelector('details.cheats').open=true`.

---

## 8. Status

- Everything in sections 4–6 is built and tested, and saved in Sarah's local Game folder.
- Chapter 2-1 and the latest playtest improvements are implemented. Use Git history and GitHub Pages deployment status to check the published revision; do not assume an older development branch is still current.

- Chapter 2-2 draft is built and tested locally only; no push or publication was requested for this draft. Use the new admin shortcuts for targeted playtests.

### Latest Chapter 2-2 playtest revisions

Cart entry supports jumping in or Space. A/Left reverses, D/Right drives forward; Q switches moving forks with a single first-use explanation. Carts smash pottery enemies for normal credit, continue through cave mouths into the next section, and stop at safe landings before regular doors or soft diggable walls. There is a new staff freight fork and repeatable return tunnels, whose far-end trampolines reset the cart at the relevant track's start so wrong route choices can be retried. `KROOMS.returnTrack`, `returnPos`, `returnToTrack` and `l5.returnOrigin` handle those loops.

The freight sign and its progression gate were removed. Visitors/Staff door signs remain, but no left-door instruction is printed on the scene. The raised waiting-room clerk is visible behind the table. The waiting room only returns to the junction; its old hidden staff exit is disabled even for older saves. Hidden discoveries show only a small sparkle; gray objects regain their color. Generic Back/Onward labels were removed. Space interactions show a !, including pottery stations. The pottery wheel is round with no board-choice menu. Sarah does not blink during dialogue.

The glaze gallery now has three hook crossings (`GLAZE_CROSSINGS`). Walking across a fragile floor drops Sarah into its own `glazepit0/1/2` room with three cups. Winning reveals a trampoline that returns her to that crossing's left bank. Reel's Q grapples safely from either bank. Wins and collapsed floors persist in `l5.flags`; the final glaze-feed chain is at `GLAZE_VALVE`. No gallery name is displayed at the top. The playable snapshot is published from main.

### Scoop, clay entry, mug proof, and fire

The shovel is now **Scoop**, an equippable buddy found in the old toolbox at the end of the abandoned spur, with a short discovery scene. `hasScoop` saves under `buddies`; E and the Buddy pocket equip him, Q digs/swings, and F remains a shortcut. `hasShovel()` now checks buddy ownership. Existing saves with a Shovel item migrate to Scoop ownership. The potter no longer grants a shovel.

The Staff studio requires a personal Ball of Clay (not the prepaid Clay Order). It checks rather than consumes the clay. The potter explains buying clay from the store or finding Scoop and digging the pile at x950 beside the entrance. `entryClay` can be retried after poor-quality results; each dig has a 20% success chance. Other completed dig sites also have a 20% workable-clay chance. The next studio door and service passage require a completed/fired Handmade Mug as proof of being a potter. Mug firing takes 25 active seconds and no longer requires a visit to another room.

The two moving Prickles warn with an orange mouth before shooting low fireballs. Jumping avoids them; the cart blocks low shots and still crushes the enemy for normal credit. Runtime `kr.fireballs` is reset when changing rooms. Gallery feed A is now a visible Space-operated valve; there is **no Dab puzzle or requirement in the glaze gallery**. The three Reel hook/pit/trampoline sequences and final feed chain remain.

### Cohesion and Burrower review

See CHAPTER_2_2_REVIEW.md for the review findings and validation. The Burrower now has a teal segmented paper body, a matching blue ceramic head and articulated digging claws, and a connected yellow spade-shaped tail. Entry equips Scoop and explains Q once. Recovery lasts four seconds; the health bar shows numbers. The boss camera keeps Sarah and the relevant tail action in view. Back rails trail the correct direction and carry her both ways. A normal-input automated playthrough defeated it from ten health without modifying boss health/phase/position or refilling player health. A maintenance-tunnel bypass of the proof mug was fixed, and reboarding near a cave exit now starts in reverse so a wrong branch is recoverable. Journal art and controls match the revised boss. Gallery dialogue uses Reel and its puzzles require no Dab.

### Directional mine and digging animation

The cave route now goes `caves → digmaze → tiles`. Studio service-pass branching remains. `MINE`, `mineState`, `mineDig`, `mineMove`, `updateMine` and `drawMine` implement an original four-direction cutaway clay maze. `kr.mine` is runtime position/movement/aim, `l5.mine` saves cleared cells, supply pockets, deposit rolls and lift completion; defeated mine cups use existing `l5.dead` keys. Arrows/WASD aim/move; holding direction+Q with Scoop digs continuously. Nib jabs two cells, Scoop bonks one, and cups retreat when hit. Hard stone shapes the routes. Two side pockets and the far-side lift are reachable. Space at the entry climbs out, Space at the lift returns to the surface; the gallery door stays manual and requires the lift to be reached once. R returns to the surface without restoring health. The surface Save Block records current health and terrain progress. Existing saves lazily initialize mine state.

`scoopMode` distinguishes a directional digging thrust from the Burrower combat strike. `scoopAim` sets the thrust direction. Ground mounds/fossils default down, walls use a sideways dig, and mine input supports all four directions. Scoop remains a single animated buddy, without a second floating tool icon. Admin shortcut `c22mine` starts at the mine entrance.

### 2026-12-27 rebuild (local only, not on GitHub)

Built from GitHub `main` b9ccc59 (Chat's Chapter 2-2) after Sarah's go-ahead: new designer story and reveal, rainbow doors, Monty removed, Level 1 sunset/coral look with walk-over treasure, lighthouse window order puzzle, far-rock pull, crates and gulls, drawbridge, Fishing License reward, town objects with color choices and a town-wide fade that lifts per object, 2-1 nook pot puzzle, canal far ring on a rock, nicer chests, distinct fish art, shop flower boxes and shop interior rugs/plants, Inka takes the clay order, admin cheats behind password **Test1**. "Painted a painting" (not a banner) restored in the opening.

### 2026-12-27 art pass (local only, not on GitHub)
- Every paper shape drawn with `cut()` now gets soft shading (light top, gentle shadow at the bottom), so the whole game reads as rounded card instead of flat blocks. `paperShade()` and the bounds recorder `REC` live next to `cut()`. Pass `{shade:0}` to switch it off for one shape.
- New shared helpers: `woodGrain()`, `shadeBox()`, `curtain()`, `wardrobe()`, `caveWall()`, `hash()`. `wallpaper()` now adds crown molding, wainscot panels and soft corner shading; `floorBlocks()` draws staggered wooden planks with grain and a baseboard.
- Redrawn: Sarah's bedroom (window with curtains and sill plant, framed pictures, braided rug, wooden bed with patchwork quilt, easel showing her town painting, carved wardrobe that opens to show hanging clothes, panelled door), Mrs. Maple's house (panelled door, gold portrait frame, shelf with books and a plant), the outdoor ground (soil layers, pebbles, soft grass and little flowers), hills and trees, all houses (chimney, shingles, siding, shutters, flower boxes, door lamp), crates and mailbox, shop doors and foundations, Level 1 sand and water, lighthouse stone walls, 2-2 kiln brick walls and floor tiles, the clay mine walls, 2-1 ground and distant cottages.
- Also: bedroom, front door and Mrs. Maple's doors now take one Space press. Removed the wardrobe and "nothing to activate" narration toasts. (The opening lines have changed since; see the game.)
- Shape pass (same day): `cut()` outlines are now thinner and tinted from the fill colour (`inkFor()`), with a narrower white paper edge (60%); sprites use a 3px edge. Reshaped: bedroom curtains (pleated, S-curve, wavy hem) plus a scalloped valance, house roofs (swept curves, flat top kept at the same height), the Hatter's top hat, toy-shop blocks (rounded, lettered), rounded shop bodies and doors, the beehive kiln, mine carts, coast rocks, festival booths and the mug stand, Undertown bar/Grotto/Potter's Studio, the shop exit door and counter, and the 2-1 clay hopper. No collision boxes changed.
- Store shapes (same day): `SHOP_H` gives each store kind its own height and `shopBodyPath()` its own outline. Pet Store has a big swept doghouse roof with a paw window; Hatter's roof is one giant top hat; Toy Shop / Odds & Ends is crowned with stacked lettered toy blocks plus a wind-up key on its side; Bakery is a cupcake (flared liner walls, two frosting tiers, sprinkles, cherry); Library's name band is a giant book (its flat top is still the standable roof at y 246); Weather has a round tower, a domed observatory, a weathervane and spinning cups; Lost & Found leans, with a patched crooked roof and a stove pipe; Arcade is cabinet-shaped with a giant joystick. Every store also has a little hanging picture sign (`bladeSign()`), and several have striped awnings (`awning()`). Doors and interactions are unchanged.

## Restore pass (2026-12-27)

Sarah reported the build had lost earlier updates. Merged the 8 never-merged commits from branch `claude/project-thread-eqpv2o` (Nov 30 to Dec 1: take the painting from the easel, fewer toasts, Prickles before judging, balloon dog fix, home polish, one-press doors), keeping the newer story (no Monty, Maple's reveal). Shop buy/sell windows (Odds & Ends, Clay Store) checked working. Trees drop 2 apples. Ground details are drawn on fixed grids so they don't flicker when scrolling, and the festival grass has no flowers. The hub is no longer faded after Level 1 (`worldFadeAmount` only covers the post-judging flash). Removed more narration toasts (Brie's shout, edge-of-map notes, pot-break note, fairy aftermath, empty stand/frame inspections).

## Chapter 2-1 art pass (2026-12-27)

Sarah: the game must be one consistent style, and 2-1 lagged behind. Redrawn, visuals only (no collision changes): sunset sky with clouds, two hill bands with cypresses, distant village with tile roofs and lit arched windows; pottery drawn as real jars/bowls/vases (`vase()`, `potPath()`, `drawStack()`); cottages with tile roofs, arched windows and shutters (`tileRoof()`, `archWin()`); Clay Store with tile roof, teal vase on the ridge, awnings and display windows; rounded bricks (`bricks()`) for walls, kiln dome, blocks and stairs; planks with grain (`plank4()`) for platforms, shelters and bridges; cobbled path edge on the ground; canal reflections, sparkles and stone banks; curved ferry hull; glazed, patterned teacups and teapots and shaded clay creatures; vase balustrade, drying rack and arrow sign. Same pass lifted Marina's Shell Shack (shell-fan roof), lighthouse ledges and the 2-2 kiln floor tiles, beams and platforms. Before/after: /mnt/project-files/art-game/art-pass/chapter21_before_after.png.

## Playtest round (2026-12-27, afternoon)

Sarah's notes and what changed (local only, not pushed):
- Trees: one tree style everywhere (`tree()`), a single crisp canopy outline with solid highlights, no soft blobs. Every apple tree shows exactly 2 apples, drawn with the same art as the dropped Apple item. The ladder tree uses `tree()` too.
- Calmer opening: bedroom wallpaper is soft wide stripes with no dots or pinstripes, no sunbeam, one picture frame, plain rug. Outdoors, the tiny fuzzy trees on the far hills, the dashed paths and grass tufts on the near hills are gone, and there are fewer background trees.
- Words only on signs and shop signs: removed the crate labels by Mrs. Maple's house and other text written on props (see GAME_GUIDE.md section 3).
- No narration of what's on screen and no gameplay explanation unless needed (see GAME_GUIDE.md section 2). Removed the storm "Smudges, stomp them" line and similar lines across the game.
- Later the same day: removed Sarah's cheek dot; calmer 2-1/2-2 backgrounds (rule in GAME_GUIDE.md section 3); new 2-1 "shelf drop" pit (CL_GAPS 2640-3240, tip shelves + cracked plank; foes and pots moved off it); mechanics table in GAME_GUIDE.md section 7b; houses and cottages redrawn (no shutters/siding); `archDoor()` helper for the lighthouse doors; lighthouse and wreck reshaped; floating coral removed; words removed from shop crates and 2-2 valves; 2-2 room titles fade after 2.5 s.
- Ideas-list round (2026-12-27): Level 1 full color (the `lit?A:B` color ternaries in Level 1 drawing now always use the lit color; only the lantern, lamp and gem sockets still depend on `l3.lit`). Teapot gang arena: camera locked to `CL_W-W`, Sarah clamped inside, `drawGangBarriers()`. 2-1 canal Save Block `CL_CANAL_SAVE` (5270, G+220); the canal teacup moved to 5450. 2-2 `KROOMS.caves.crawl=[340,550]`: a solid squeeze (`kilnSolids`, skipped while ducking), a rock top platform (`rock:true`, not drawn as a plank), forced crouch inside, recipe pickup at the middle; drawn by `drawCrawlRock()`. Breakfast Plate recipe in `CRAFT_RECIPES.chef` with `later:"Turkey Bacon"`; cooking cards shrink to fit 4. Picture hints `kPicHint("cart"|"dig")`. Farming is planned, not built.
- 2026-12-28 round: `WORLD` (outside) is now 3700, with `BARN_X=3440`, `TURKEY_PEN=3110`, `drawBarn()`, `drawTurkey()`, `gobble()`, a new scene `"barn"` (`drawBarnInside`, `barnInteract`). The Waffles chain is in `wafflesHub()`, with flags `l2.boneAsked`, `l2.boneGot`, `l2.barnOpen`, `l2.barnSeen`. `digTownFossil()` adds "Dino Bone". The boss defeat in `updateWorm` gives "Pottery Degree". The Potter stall uses `POTTER_X=110`, `drawPotterStall()` (drawn before Sarah in `drawFestival`), `townPotter()`, `VENDORS.potter`, and `l2.degreeShown`. `lockedDoor()` hints at the degree. Cheat `homeL2`. The 2-2 design review is in `CHAPTER_2_2_REWRITE.md`.

### 2026-12-28 playtest fixes (Sarah)
- Tree shaking always allowed; taking the ladder shakes the ladder tree.
- Scenery vs interactive must be clear from the art (rule in GAME_GUIDE.md section 3): `bgProp()` soft scenery; the 2-1 shelf-drop beam is solid (high road); the yard table bowl is a breakable pot; the canal-bank cottage and steps are gone; the hill cottage answers a knock.
- No gray glaze on teacups or the teapot gang.
- 2-1 peek chest shows the whole shared chest through an arched opening; pottery wheels and the trim bench redrawn from real parts; the bump tilts with the hill.
- Later the same evening: digging is Scoop on Q, down into red clay only (no sideways walls, no seams, no "!"); only the equipped buddy acts everywhere; cart ducks through the Diggings squeeze; the Clay Mine is a real platform room under a rock wall (red clay plugs, ladder out, lift up); gallery has slippery glaze puddles that dry per pipe, framed paintings under glaze, a red valve wheel with the gold Reel ring, two pendulum swing rings per crossing, and three drop fights (cups; teapots; the whole gang with vents and rolling balls) with a camera pan to the trampoline; paper tears on every floor that gives way; padlocks on locked doors and on the Burrower's doors until it's beaten (Save Block before every boss); 2-3 has no exits back into 2-2; the Burrower can be hit on the head, roars at half health, throws clay balls, sends decoy bumps, and the slab only stuns it. Full rules in GAME_GUIDE.md.

**2026-12-28 late:** Touch controls for phones and tablets (📱 Touch controls button by the title; on-screen buttons send the same keys as the keyboard; multi-touch; phone keyboard for the speakeasy password). The Burrower win now ends Chapter 2-3 in the arena: the Folded Door unfolds on the clay floor at x 760 after a camera pan, and one Space press goes home. The right-hand arena door was behind the chimney wall and could never be reached, so it is gone. The arena's diggable floor is plain red clay; its pillars, slab and walls are gray stone. The Door Storeroom room stays only for older saves.
