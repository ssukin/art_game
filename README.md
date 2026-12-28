# Sarah and the Fading World

A small, self-contained 2D browser game prototype. It uses one HTML file, simple canvas drawings, and no external libraries or downloaded art assets.

## Play

Open `index.html` in a desktop browser, or upload it to a GitHub repository and enable GitHub Pages.

## Look and feel

The game is styled as a paper-craft adventure: characters are flat cut-outs with white paper borders that flip paper-thin when they turn around, the world is built from rounded cardstock hills and patterned ground blocks, and everyone talks in comic speech bubbles. Everything is still drawn in code on a canvas, with no downloaded art.

## Controls

- **A/D** or **Left/Right arrows**: move
- **W** or **Up arrow**: jump, or climb up Mrs. Maple's ladder
- **S** or **Down arrow**: climb down the ladder
- **Space**: activate nearby doors, chests, signs and people; advance dialogue
- **Q**: Buddy power — with Dab, bring hidden things back into view (doodles burst into coins); with Reel, hook any ring or cast a line
- **E**: swap the equipped buddy (once you have more than one, Scoop included). **F** is Scoop's digging shortcut
- **I**: open or close Sarah's Pockets (inventory)
- **R**: go back to the last checkpoint (this never saves the game)
- **Running out of health:** a "Sarah crumpled up!" notice appears, then the game loads your last save from a Save Block (press Space or wait a few seconds). Anything since that save is lost.
- **Arrows / W / S + Space**: pick an answer when a conversation gives you choices

A pink **!** appears over Sarah when she's next to someone she can talk to (people and flowers). The on-screen Activate button works like Space (and becomes **Continue** during dialogue). You can also click the screen to advance dialogue.

## Sarah's Pockets

The inventory has five pockets: **Items**, **Key Items**, **Buddy**, **Journal**, and **Hints** (your current goal and progress checklist). Use the arrow keys to pick a slot, **Tab / Q / E** to switch pockets, and **Space** to use an item. Click the **X** at the top right, press **I**, or press **Esc** to close Pockets. The Journal's enemy list scrolls with the **mouse wheel**, **Up/Down**, **Page Up/Down**, or its clickable scrollbar; **Home/End** jumps to the top/bottom.

## Structure: hub and spokes

The town is **Level 0**, the hub you keep coming back to. It has two parts: **Part 1** (Sarah's home and the road) and **Part 2** (the festival). High above the festival is a long **second floor** with six doors, all visible from your first visit. Each door leads to a standalone level (a "spoke"). The first is unlocked at the end of Level 0, and finishing each level unlocks the next door. The doors come in rainbow order: **red** (Level 1, the Watercolor Coast), **orange** (Level 2, starting with Chapter 2-1, the road to the Clay Store), then yellow, green, blue and purple (later chapters). Locked doors look faded; a door you can use is bright.

## Level 0 — Part 1: Home and the road

Sarah starts in her bedroom (the bed is bouncy). Open the wardrobe, then walk into the Health Potion and Road Chest Key to pick them up. Press Space once at the front door to go outside. On her first exit Sarah notices a gate that appeared overnight — locked, with the art festival on the other side.

Along the road: a mailbox with a letter from the Festival Committee and a flower that tells her the fountain is spraying the wrong way. Use the Road Chest Key on the chest to release a **Turnip**. Jump into the fountain's upward stream to ride it up and grab **Grandma's Chest Key**. The Save Block saves your progress without restoring health. Another flower gives Sarah three coins. Climb the art crates onto Mrs. Maple's roof for the **Festival Pin**.

Past Mrs. Maple's house, lightning rips the sky. One flower at the far end of the road turns gray and starts crying, and ink **Smudges** appear — stomp them for a coin, or lose 1 health if they touch you. Grab the ladder leaning against the tree and bring it to Mrs. Maple, who sets it against her shelf. Climb up and use Grandma's Chest Key to free **Dab**, Sarah's paintbrush little buddy.

Bring Dab to the gray flower, equip him, and press **Q** nearby to restore its color. The flower automatically thanks Sarah and gives her the **Town Gate Key**. Talking to the gray flower alone does not restore it. Return to the gate at the far left and unlock it to finish Part 1, then press Space to continue to Part 2.

## The story

On festival day, the town's **designer** (the person who drew the whole town: every color, every curly roof) passes away. That's the moment the sky tears in Part 1. Without a designer, the town's color slowly fades. When the designer died, a new second floor appeared above the festival with **six rainbow doors**. Each door is a trial, and whoever makes it through all six becomes the new designer. **Nib**, the designer's pencil, fell from the sky and waited for one person, and picked Sarah. Who the designer was doesn't matter to the story (it isn't Grandma).

Hints come before the reveal: Gus says the floor above the elevator wasn't there yesterday, and when Dab pops out of the chest, Mrs. Maple says her grandmother always said it would open on the day the town needed it, and that she'll explain "after the festival." Sarah learns the truth after the contest judging: there's a quick gray flash, Smudges soak up the color, and once Sarah stomps them the color comes back and Mrs. Maple explains everything, then ties the balloon dog to Sarah's backpack.

**Bringing color home.** Each finished door gives Sarah a buddy, a skill and an object to place in town. Each object has a little picture on it that hints where it belongs. Placing it lets Sarah pick the colors for that spot. The town itself always stays in full color.
- **Red door (Level 1):** Reel (fishing, and hooking rings), plus a **Fishing License** stamped with a picture of a lake dock. Hang it in the empty frame on the lake's fishing dock and choose the color of the dock flags (coral pink, sunset orange or sea teal). Lily pad flowers bloom in the same color.
- **Orange door (Level 2):** Scoop (digging), plus the **Handmade Mug** made in Chapter 2-2, stamped with a picture of a striped stand. Put it on the empty stand between the general store and Chef Crumb's kitchen and choose the awning color (terracotta, sky blue or lavender).

## Level 0 — Part 2: The Festival Fiasco

**The orchard.** Part 2 starts in the town orchard: a sign that says "The Orchard" and four apple trees (press Space beside a tree to shake it). A path in the orchard leads to the lake, where a lakeside tree has 5 coins in its branches, so you can earn the entry fee before registering. Walk left out of the orchard to go back to the (cleared) Level 1 road. If you skipped the Festival Pin on Mrs. Maple's roof, it's still there. At the end is the **Registration table**. Entry costs 5 coins, or it's free if you're *wearing* your Festival Pin (Pockets → Key Items → Festival Pin → Wear). The Registrar notices whether you're wearing it. You can also **Try bargaining**: guess her favorite color. Cyan gets you in free (she's a CMYK girl, even on a screen). Any other color earns the same joke, and you still pay. Bargaining works once. If you walk in wearing the pin, she still gives you the color quiz for fun and makes the CMYK joke. Then she tells Sarah about the art contest. The same Registrar takes your contest entry later.

**The main story:**
1. **Arrive.** Townsfolk recognize Dab from the old stories (Dab helped paint the town long ago). Mr. Umber says "today of all days" and won't explain. He teaches the hiding trick (hold Down/S by a crate).
2. **Contest (optional).** Talk to the Registrar to enter Sarah's painting, a Ball of Clay or Lopsided Teapot made at the Clay Corner, or both a painting and a clay piece. Either entry can come first; entering one keeps the other option available until judging. Entries are optional, and taking part wins one 20-coin "for trying" award whether you enter one piece or both.
3. **Free Mr. Biscuits.** His head is stuck in the jungle gym. Sneak a curl from Brie's butter swan (2 Butter Pats) and grease him free.
4. **The chase.** Brie chases you. Jump crates, duck behind them, and choose "Sorry." when caught (refuse twice and you get a buttery slap).
5. **Find Nib.** Dab's Q by the art-supply stand reveals a doodle staircase up to Nib the pencil (Q jabs).
6. **Prickles.** A tall, spiky creature blocks the stage. You can't jump over him or on him, and touching him hurts. The waiting crowd points you to something sparkling by the Weather Station (Nib). The crowd (and Mr. Biscuits, once freed) waits on this side of him. Prickles has a health bar and takes two Nib jabs. Then everyone walks to the stage, the cat hops onto the judge's seat, and the results begin; the cloth falls away before the painting is revealed.
7. **Results.** Juniper wins with her painting "Our Town, in Color": the whole town from up on the hill.
8. **Finale.** KRAKA-THOOM. For a moment the whole festival goes gray as Smudges soak up the color. Stomp or jab all six and the color comes back. Mrs. Maple hurries over and explains the designer, the fading and the six doors (see The story). The rainbow doors are on the festival's **second floor**: a long sky walkway from the top of Gus's elevator shaft to above the stage. The red door is at the right end. Mrs. Maple ties the **balloon dog** to Sarah's backpack. One hop floats Sarah up to the second floor, then the dog slips loose. A Save Block sits right before the red door, which opens with one Space press.

**Around town (optional):**
- **The lake** (door in the orchard): chicken coop and Waffles the dog, who won't let you in but would love dog food. Collecting all five tree coins has no completion alert. A **Fishing Area** sign stands on the dock, but nobody has a pole to spare yet — Sarah finds Reel in Level 1. (With Reel equipped, press Space or Q at the end of the dock to cast; when the bobber is yanked under you have 2 seconds to press Space or Q. Both buttons reel in fish at the lake, coast, and clay canal.) Falling off the dock costs 1 health and puts Sarah back on the dock.
- **The hole** near the entrance. Its sign is faded gray until Dab (Q) restores it: "Dig crew entry here." Jump over the hole, or fall in to reach **Undertown**, a full underground floor with a bar (pick up the **Town Map**), the Grimy Grotto club (a bouncer won't let you in), a closed Potter's Studio, Lost & Found, Arcade, a crooked-roofed Alchemy shop with a bubbling cauldron, a sewer tunnel, and a dinosaur skeleton stuck in the dirt (dig skills coming someday). A trampoline bounces you back up.
- **Chef Crumb** opens a cooking recipe window: **All recipes** shows all recipes, including ones whose cards or ingredients you lack; **Can make** filters to ready recipes. Each recipe shows ingredient counts, missing materials, output, and quantity. The glowing card near Clay Corner unlocks Turnip + Butter Pat → Health Potion; the Cheese recipe unlocks 2 Butter Pats → Cheese Wedge (+3 health). The Soup Recipe in the Chapter 2 pottery-nook chest unlocks **1 fish + 1 Turnip + 1 Pot use → Soup** (+5 health when eaten). Each Pot has five uses; the remaining uses appear in Pockets and the cooking window. Recipes remain learned once found. Their cards stay in Key Items and are not listed as ingredients; only actual materials and pot uses appear in the checklist. Select a recipe and confirm **Cook** to use ingredients; **Back**, **Close / Cancel**, and **Esc** let you leave without cooking.
- **Balloons and the sky:** Inka sells balloons for 5 coins (next jump twice as high). The Library roof chest has a Turnip, the Cheese recipe and 15 coins. From the roof, four coin clouds lead to a one-time fairy (+5 max health and a full heal). After she leaves, a Smudge appears on the cloud immediately below her, leaving Sarah's cloud clear.
- **Gus** is fixing the elevator to the second floor, which appeared overnight. Shops are "Closed for Festival" with joke signs, including a Pet Store (dog food, someday), the Hatter's and a Toy Shop. Next to the butter swan are a balloon dog and a melting ice duck.

**Little buddies:** Dab (Q finds hidden doodles), Nib (Q jabs) and Reel (fishing). Swap with E or in the Buddy pocket.

**Pockets:** Items (things you use up), **Key Items** (important things you can't get rid of: keys, the Town Map, recipe cards, the Festival Pin), Buddy, **Journal** and Hints.

## Level 1 — The Watercolor Coast

The red door on the festival's second floor leads into Level 1. It's split into sub-levels, each with a title card.

**1-1: The Watercolor Coast.** Sarah lands face-first on a beach that's still wet paint, with the colors running into the sea. The coast is a sunset-and-coral page in full color, with coral reefs under the water. Lighting the lighthouse lamp makes the lantern glow and sends its beam across the coast.
- **Marina**, a hermit crab who runs (and is) the Shell Shack, says the sand and sea are full of treasure. She trades **3 Seashells for her Shell Shield**: use it from Pockets and a bubble blocks the next **2 hits**, then breaks away.
- With Dab equipped, **Q** paints hidden things in the sand back into view: Seashells, little piles of coins and a **Heart Necklace** with a big red heart-shaped gem (the **Red gem**). Walk over them to pick them up. There's no digging in Level 1.
- Past the first stretch of beach are the **Tide Flats**. The tide goes out for about 6 seconds, then rolls in and stays in for a few seconds. Run across while it's out, or wait it out on one of the two tall rocks. Get caught on the flats when the water's up and the tide sweeps you back to the last safe spot (-1 health). There are four rocks along the way, and hidden treasure on the flats, too.
- After the flats, the old dock out to the shipwreck has faded away. Use Dab (Q) to paint it back, then run along it (watch the gulls overhead) and hop across the rocks to the **shipwreck**. The treasure chest on its deck turns out to be **Reel**, the fishing-pole buddy. He explains the lighthouse lamp is failing and needs three gems: **Red, Green and Blue**. He also explains the ring rules: Reel can hook **any ring**. A ring over your head swings you. A ring across a gap (on a rock or the far bank) pulls you over. A ring on something that moves (a boat, a cart, a drawbridge) pulls that thing to you.
- Fish from the back of the shipwreck (Reel can also fish off the hidden dock, the rock two to the left of the boat, and the rock just to its right). You'll catch between 1 and 5 Sea Perch, then hook the **Blue Gem**. Falling in the sea costs 1 health.
- With Red and Blue in hand, hop the two rocks past the boat. After that there's only open sea. A **gray sign** on the last rock is blank until **Dab (Q)** brings back its picture (no words): a fishing line hooking a hoop on a pole. Equip **Reel** and press **Q** facing a nearby **hoop on a pole** to hook it and **swing** from it (**Left/Right** pump the swing). While swinging, press **Q** again to hook the next hoop. There's a chain of three, and the last one is over the sand. **Up** lets go with a leap and **Down** drops straight down. Falling in the sea costs 1 health.
- Then a **pit** too wide to jump, with a hoop hanging from an arm above it. Jump toward it and press **Q in mid-air** to hook it, then swing (**Left/Right** pump the swing). Press **Up** (or Q) to let go and fly off to the far side. Falling in the pit costs 1 health.
- **The far rock.** Past the pit, the beach ends at open sea. A picture sign shows the trick: a ring on a rock far across the water. Face it with Reel equipped and press **Q** to hook it and pull yourself all the way over (like a hookshot). A mooring post on the near bank works the same way for the trip back.
- **Crates and gulls.** From the rock, hop a row of floating crates while two Gulls swoop at you. Falling in the sea costs 1 health and puts you back on the last solid ground.
- **The drawbridge.** On the next stretch of beach there's a Save Block, a Sidecrab, and a river with a drawbridge standing straight up on the far side. Its ring is at the top. Hook it with **Q** and the bridge swings down to you. Cross it to reach the lighthouse (another Sidecrab patrols the last stretch).

**1-2: The Gray Lighthouse.** Every few seconds an ink drip falls from somewhere above (it hurts if it hits Sarah, and about 1 in 10 turns into a Smudge where it lands). A tall vertical climb (extra-long, with a new stretch above the big landing) with static and **moving platforms**, plus **cracked shelves** that shake and crumble about a second after you land on them (they grow back after 3 seconds). Several are on the main path, including a run of three right before the top, and the Save Block before the boss sits on the solid shelf just after them. (blue, with ◀ ▶ or ▲▼ arrows) The only Save Block in Level 1 sits on the last platform before the boss deck; otherwise your checkpoint is the start of the beach, then the lighthouse entrance.
- **Three gray windows** line the climb (low, middle and high). Stand near one with Dab equipped and press **Q** to color it in: each window turns red, green or blue. Their bottom-to-top order is the order the gems go in the lamp (it changes each new game).
- The **Green Gem** is hidden in a painted-over gray nook high on the left, above the big landing. Getting there: ride a lift up, step onto a cracked ledge that crumbles a second after you land on it, then jump onto a moving bar that's packed with Smudges. You have to land on top of them to make room. Once you're in the nook, use Dab (Q) to reveal the gem. The Smudges on the bar come back if you return to the landing.
- At the top: a **Health Potion**, then the boss, **The Blot**, a giant ink squid. Jab its tentacles with Nib when they slam down (a slam that lands on Sarah costs 2 health), dodge falling ink drops (watch their shadows; about 1 in 10 turns into a **Smudge** on the deck) and stomp its head when it rises over the railing (1 damage per stomp). It has a health bar.
- At the lamp, Reel asks which gem goes in each socket, bottom to top. The right order (the windows' order) lights the lighthouse and turns the whole coast into a sunset. The wrong order makes the lamp sputter and the gems pop back out (no damage), and Dab hints at the windows. If the Green Gem is missing, drop down the gap on the left of the deck to go find it. On the lamp shelf Sarah finds an old **Fishing License**, signs it, and takes it home.

**New creatures:** Sidecrabs (stomp only when their claws are down), Gulls (swoop to steal a coin; hit them while they're low to get it back), Hermit Smudges (too hard to stomp until Nib flips them over; then stomp or jab again).

## Back in town after Level 1 (the hub)

When the lamp is lit, its beam swings up to point at the sky, right where Sarah fell in. Dab explains that when a page is whole again, its light shines back through the door it came from, like a bookmark showing the way home. Sarah steps into the beam, the "Level 1 complete!" screen appears, and **Press Space to head home to town** carries her up through the inky dark and out through the red door onto the festival's second floor. A "Level 0 — Back in Town" title card appears.

**Replaying Level 1.** The Level 1 door on the second floor (marked ✓ LEVEL 1) can be entered again. The replay starts on the beach with the coast already in full color: Reel is with you, the three gems are already in the lamp, the windows are colored, the drawbridge is down and The Blot is gone. Creatures, treasure, the tide flats, the hidden dock and the lighthouse climb are all there to play. At the top of the lighthouse, step into the beam to ride home.

**The town stays in full color.** The fading happens on the level pages, not in the town. Every object Sarah brings home goes in its own spot in town, and she picks its color.

**Coming home, step by step:**
1. The beam drops Sarah out of the page door, and **Gus's newly fixed elevator** carries her straight down to the ground floor. The temporary doodle steps used to reach Nib are now gone and cannot be climbed. Gus welcomes her home, explains that the festival is over and some shops have reopened, and suggests taking her new fishing pole (Reel) to the lake. (Ride the elevator back up to the second floor any time.)
2. **Mrs. Maple** comes over, tells Sarah to find a spot in town for whatever she brings home, and points Sarah at the **orange door**. As a small favor while she's there, Inka ran out of clay and has a prepaid **clay order** waiting at the Clay Store on the other side. Bring the Clay Order back to **Inka** at the Art Supplies booth for 15 coins.
3. The town opens up to explore. **Quill**, outside the library, can show you **The Great Sketchbook** (optional): the Watercolor Coast page is back in color, five pages are still fading.

**Doors on the second floor.** All six rainbow doors are there from the start. The red door can be replayed (see above). The orange door opens once the coast is restored and leads to Chapter 2-1. The yellow, green, blue and purple doors are faded and padlocked ("The doors open in rainbow order").

**Things to do in town now:** The festival is over: the registration table, sculptures, contest stage, bunting and booths are packed away (except Chef Crumb's kitchen and the Art Supplies booth, which stay open). Mr. Biscuits the cat now suns himself outside the pet store. Shops that are closed have an **ON VACATION** sign.

Open shops have an **OPEN!** sign. Press Space at the door to **go inside**, walk up to the counter and talk to the shopkeeper behind it. Press Space at the EXIT door to leave.
- **Paws & Claws pet store:** Polly sells Dog Food for 4 coins (bring it to **Waffles** at the lake and he trades you 3 **Fresh Eggs**) and **Bait ×3 for 5 coins**.
- **Odds & Ends general store** (the old Toy Shop, near the festival entrance): Mr. Tally first asks whether you want to **Buy supplies**, **Sell my items**, or **Just looking (leave)**. Buying opens his stock; selling opens Sarah's sellable inventory. Select an item, adjust the quantity with **+ / −**, and confirm **Buy** or **Sell**. Each window shows your coins, ownership, unit price, and total. **Leave shop** or **Esc** closes the menu without a transaction; **Back to Mr. Tally** returns to the first question. Arrows select items, Enter or Space confirms, Tab switches Buy/Sell, and Page Up/Down changes pages. **All fish** offers a bulk sale, confirmed with **Sell all fish**. Key items cannot be sold. Buy prices: Health Potion 12, Turnip 8, Butter Pat 4, Cheese Wedge 8 coins each. Sell prices: Lake/Sea Perch 3, Sunfish 6, Sea Bass 6, Pufferfish 8, Catfish 15, Swordfish 20, Golden Koi 40, Seashell 4, Turnip 5, Fresh Eggs 2, Health Potion 6, Shell Shield 8, Lopsided Teapot 6, Cheese Wedge 4, Ball of Clay 3, Dog Food 2, Balloon 2, Butter Pat 2, Bait 1.
- **Chef Crumb's Kitchen** still cooks from recipe cards, and **Inka's Art Supplies** still sells balloons.
- **Fishing** at the lake works now that Sarah has Reel. If you have Bait, each cast uses one: fish bite faster and rare fish show up much more often.
- **Undertown shops** are open (go inside each one):
  - **Lost & Found:** Mr. Pocket hands over the **Old Sketch**: the very first plan of the town, with a fountain, a few curly roofs and Dab doodled in the corner.
  - **Underground Arcade:** Pixel's **Stop the Smudge** mini-game (1 coin to play; press Space when the Smudge is in the box; 2 coins per bullseye over 3 rounds).
  - **Alchemy Shop:** Madame Fizz opens a potion recipe window with **All recipes** and **Can make** filters. Brew a **Health Potion** using a fish and **1 seashell**, or choose the separate fish-and-**3 coins** recipe. Ingredient counts show what you have and what is missing. Choose the fish with the on-screen arrows or **Q/E**; the first selection favors the cheapest fish. If that fish runs out, select another before brewing again. **+ / −** adjusts the batch quantity; **Brew** confirms. **Back**, **Close / Cancel**, and **Esc** leave without using anything.
- Still closed for later: the Grimy Grotto and the mysterious gate.

**Shaking trees.** Stand beside an orchard tree, the lakeside tree, or the road's ladder tree (after collecting its ladder), then press **Space** or click **Shake the tree**. The first shake drops **2 Apples**. Fruit disappears from the tree and stays harvested in saves. Later shakes have a **50% chance** of a Branch, **10%** of a Smudge, and **40%** of nothing. Smudges fall before attacking; stomp them or jab them with Nib. Apples restore **2 health** when eaten from Pockets. Mr. Tally buys Apples for **2 coins** and Branches for **1 coin**. There is a short pause between shakes, with no alert for an empty tree.

## Level 2 — Chapter 2-1: The Road to the Clay Store

Through the second door, Sarah lands on a landing above a pottery village. The orange door is the second trial, and picking up Inka's clay is a small favor on the way. The kilns on this page went gray this morning, and the fading is spreading. A "Chapter 2-1" title card appears. The door back to town (marked TO TOWN) stays at the landing for the whole trip until the end of 2-1.

1. **Arrival and the faded sign.** Walk left past the edge of the first screen for a **secret chest** (20 coins and a Health Potion). A villager by her drying rack welcomes you, and you pick what to ask her: where the Clay Store is, whether anything strange happened today (the kilns went gray this morning), what she is drying (she offers a **Ball of Clay for 5 coins** or a **Pot for 10 coins**, and explains that each Pot holds liquid dishes and can be reused five times; you can buy or decline), or whether there is anything fun to find (she tells you to go left past the door for a treasure). Use **Dab (Q)** on the faded sign at the fork: "CLAY STORE →". Just past it, a side path lets you **peek through a gap in a brick wall** at a chest you can't reach from this side.
2. **The pottery yard.** Brick stacks, a worktable and shelves. The cracked shelves farther in **tip under Sarah's weight** about a second after she lands (they come back after a few seconds). A second, higher row of tipping shelves holds extra coins; the lower route passes clay creatures. **Cracked pots** break when you stomp them or bump them from below with Sarah's head (some hang from hooks); some hold a coin. Plain pots are just scenery. A fallen rack funnels the routes into a narrow passage.
3. **The narrow passage.** Two **Clay Creatures** patrol between tall stacks of pottery, with small cracked ledges above them that **crumble and fall** a moment after Sarah lands (they come back after a few seconds). Stomp one or jab it with **Nib (Q)** to break it.
4. **The rolling clay road.** The road slopes downhill. A blinking light on the delivery chute warns you, then a big ball of clay rolls down every couple of seconds. Wait on the raised **shelter platforms** and let each ball pass underneath, then dash to the next shelter. Later shelters are farther apart, and there's a low brick stack to jump. A short detour above one shelter has coins and a pot. At the bottom the balls drop into the **collection pit**; cross it on three **cracked planks** that fall away if you stand still.
5. **The hidden pottery nook (secret).** Tiny pink painted footprints lead under one of the shelters. Using Dab (Q) anywhere around them (even standing up on the shelters) gets a nudge from Dab that you could crouch and crawl through. **Press Down or S while standing at the opening** to crawl into an abandoned pottery nook. The same controls at its left-hand opening take you back out; Space is not required. Inside is a **pot puzzle**: a gray picture on the wall shows three pots on a little table. Dab (Q) brings its colors back. Stand at each spot on the low table and press **Space** to swap that pot (a terracotta vase, a blue round pot or a yellow jug) until the table matches the picture, left to right. Then a doodle staircase appears up to the chest you glimpsed behind the wall near the start: **10 coins, Bait ×3, and the Soup Recipe**. The recipe needs 1 fish, 1 Turnip, and a use of a reusable Pot; Soup restores 5 health when eaten. If you opened this chest in an older version, check it again to collect the recipe without repeating the other rewards. Press Down or S at the opening on the left to crawl back out.
6. **The canal.** A small ferry waits on the far bank with a metal ring on each end. At the canal's edge, use **Reel** (Space or Q) to hook a ring and pull the ferry over. Hop aboard, then use Reel to **hook the hoop on the post across the canal** and pull yourself over. **Gulls** circle the canal and swoop at Sarah while she hooks and rides (like the Watercolor Coast gulls, they snatch a coin, or peck if she has none; stomp them or jab them with Nib). It works both ways: from the ferry, hook the hoop on the other bank to go back, or from either bank hook the ferry's ring to call it over. Falling in the water costs 1 health.
7. **The far bank.** Fish at the little **fishing dock** with Reel (the canal has its own fish, see below). Find coins and pots under the canal-side steps. Then comes a partly faded staircase: use **Dab (Q)** to paint its missing steps back and climb toward the upper village.
8. **The uphill route.** The upper village floor drops away into a deep pit, so climb over it on **cracked slabs that crumble** a moment after Sarah lands, with two sturdy drying racks to rest on, up to a wide landing with three clay creatures (with perches above for dodging). Then cross the small collection pit (on another cracked plank, or by jumping) and work up the **uphill delivery lane**: here the balls roll down toward you, so wait on the shelters between them.
9. **The teapot gang.** Just before the Clay Store, a big **Teapot** and two **Teacups** block the way: you broke too many pots on the way up, and they want revenge. Pick what Sarah says, starting from their very first line. Almost every answer starts the fight right there (the big Teapot takes 7 hits, each Teacup takes 5). The gang doesn't stand still. The teacups run around the courtyard, then crouch and do a **high jump slam** at Sarah (the landing sends out a shockwave, so jump over it or keep away). The big Teapot walks from spot to spot and stops to blow a **blast of steam** from its spout (it hurts if you're in front of it, so get behind it or out of range). But if Sarah denies it twice and then says **it was the person at the beginning of the floor**, they stomp off to check, and the fight waits until after the Clay Store (see step 11).
10. **The Clay Store.** Go inside, ask the Shopkeeper questions, shop for your own clay or pots, and choose **Collect the prepaid order** to receive the **Clay Order** (Key Items). Sarah stays inside afterward. Use the **Save Block** in the store to record your progress without healing, and use the **EXIT door** yourself when ready. You can also leave before collecting the order without starting the next story event.
11. **The way home fades.** After Sarah leaves with the order, the next event depends on her earlier choice. If she already beat the teapot gang, the fading scene begins. If she blamed the villager and postponed the fight, the gang returns first; beating them then starts the fading scene. In a "far below" view, the return door at the landing fades to gray and disappears. The Shopkeeper says the gray started at the kilns, and Sarah decides the trial must be past them: if they bring the page's color back, the door comes back too. "Chapter 2-1 complete!" appears afterward.

**New creatures:** the **Clay Creature** (2 XP; stomp it or jab it), **Teacup Monsters** (1 XP), sprinkled along the way. They walk back and forth (no hopping or shaking) and take two hits: the first cracks them and the second breaks them. Teapot Monsters (2 XP) only show up in the teapot gang.

**Signs and hints:** this chapter has few signs (the fork sign and the Clay Store's own sign) and doesn't explain each section. The Hints pocket just shows the goal ("Ride Gus's elevator up… the orange door…" and then "Head past the kilns to finish the orange trial…").

Regular teacup and teapot monsters reveal a health bar after the first hit. The teapot gang shows health bars throughout its fight. A successful hit makes these enemies flash briefly, turn, and move in the opposite direction instead of pausing. Boss enemies change direction too, including airborne teacups.

**The Clay Store has a Save Block.** Saving records current health without restoring it, and Continue returns Sarah inside the store with the order, purchases, and pending fight branch intact. Outdoor checkpoints at the delivery road, both canal banks, wide landing, and courtyard still do not save. **R** returns to the current checkpoint. Running out of health loads the last Save Block save, including the store save if you used it.

**Personal pottery purchases.** At the Clay Store, choose **Buy clay or a pot for myself** before collecting the prepaid order. Balls of Clay cost **5 coins**, and Pots cost **10 coins**. These purchases use your own coins and stay separate from the prepaid Clay Order. The seller explains the Pot's five uses; the shop remains available after collection. Back/Leave lets you cancel without buying. Each cooked serving of Soup uses one Pot use. A Pot wears out after its fifth serving; multiple Pots provide five uses each. Pot durability is preserved in saved games.

## Fish

| Lake (town) | How rare | Sea (Watercolor Coast) | How rare | Canal (pottery village) | How rare |
|---|---|---|---|---|---|
| Lake Perch | common | Sea Perch | common | Canal Minnow | common |
| Sunfish | uncommon | Sea Bass | uncommon | Reed Pike | uncommon |
| Catfish | rare | Pufferfish | uncommon | Clay Carp | uncommon |
| Golden Koi | very rare | Swordfish | rare | Rainbow Trout | very rare |

Mr. Tally pays 3 for a Canal Minnow, 7 for a Reed Pike, 12 for a Clay Carp and 25 for a Rainbow Trout.

On the coast, the Blue Gem still turns up within your first 1–5 catches.

## Saving

The game **saves in your browser when you use a Save Block**. Saving does not heal Sarah. Continue restores the health she had when she saved. When you open the game again you get **Continue** or **New Game**. Continue puts you back at your last Save Block with everything you had at that moment: pockets, coins, buddies, XP and level progress. Anything you did after that save (fish caught, things bought or sold) isn't kept unless you save again. New Game wipes the browser save.

A browser save only lives in that one browser on that one computer, and clearing browsing data erases it. For a backup, use the buttons under the game:
- **Download save** downloads your last Save Block save as `sarah-fading-world-save.json`.
- **Load save file** loads one of those files back in (on any computer or browser).

## XP and leveling up

Defeating creatures earns **XP**. A Smudge, Prickles and a Sidecrab are worth 1 XP each, a Gull, a Hermit Smudge or a Clay Creature 2 XP, and The Blot 10 XP. The XP bar sits under the health counter. Reaching Lv 2 takes 15 XP, and each Lv after that needs 10 more than the last (25, 35, 45…). On a level up the game freezes, confetti falls, and an announcement shows the new level: **+5 max health and health refilled**. Press Space to keep going.

The **Journal** tab in Pockets shows Sarah's level and XP, plus a page for each creature: how many you've defeated, how much XP each is worth, where it lives and how to beat it. Creatures you haven't beaten yet show as gray silhouettes.

## Admin Cheats Only

The cheat panel under the game is locked. Type the password **Test1** in the box and press **Unlock** (or Enter) to open it.

Below the game there's a red **Admin Cheats Only** box for testing. **Start Level 0 — Part 2** begins in the orchard with the Turnip, Festival Pin and Dab. **L0-2: festival (registered)** skips straight into town. Other buttons jump to after the chase, the contest results, or the Smudge fight, **Hub: back in town after Level 1** jumps straight to coming home, and **Replay Level 1 (from the hub)** starts a replay, **Hub: general store (fish + bait)** drops you inside Odds & Ends at Mr. Tally's counter with fish, bait and shells to sell, **Clear saved game** deletes the browser save, and **Restart from the beginning** starts a new game in Sarah's bedroom after you confirm (the browser save is kept until you use a Save Block). Level 1 buttons (**Start Level 1**, then **L1: …**) jump to the beach, the tide flats, the hidden dock, the shipwreck chest, the fishing spot, the swing hoops, the far rock (with the crates and gulls), the drawbridge, the bottom of the lighthouse, the big landing (for the Green Gem detour), the top of the lighthouse and the boss fight, plus **Give all 3 gems** and **Give Shell Shield**. Chapter 2-1 buttons (**Start Chapter 2-1**, then **2-1: …**) jump to the landing, the delivery road, the canal ferry, the upper village and the Clay Store courtyard. **+20 coins** tops up your wallet, **Level up now** triggers a level up, and **Fill & open Journal** fills in every Journal page. **Restart Level 1** reloads the page.

`movement_test.html` is the earlier movement-only prototype and can be kept in the repository as a separate reference.


## Chapter 2-2 — playable development draft

This local draft continues after the return door fades at the end of 2-1. It is not finalized. The marked **2-2 DRAFT** door past the Clay Store opens a warning: “This chapter is still in development - please proceed with caution.” Choose Proceed or stay in 2-1. A development badge remains visible throughout the chapter.

For a quick test, open `index.html`, expand **ADMIN CHEATS ONLY**, and select **Start Chapter 2-2 (development draft)**. There are separate shortcuts to the pottery studio, digging caves, and worm fight. These change the current play session; use a normal Save Block to save. The game remains self-contained in `index.html`; no new assets or server are needed.

### Walkthrough

1. **Working kilns.** Save near the entrance. Reel's Q rights the tipped cart; it remains in the world. Jump in, or use Space nearby, to ride. A/Left reverses and D/Right drives forward. Up jumps out, Down steps out. The cart smashes pottery enemies for coins, XP and journal credit without hurting Sarah. There is no freight sign or sign-reveal requirement. No opening dialogue tells you to use the cart.
2. **Freight tunnels.** The cart rolls while Q lets Reel switch tracks. The first fork explains this once. Two cave mouths show the routes ahead: deliveries or the studio spur. Change tracks before reaching the split; reverse if you need more time. The selected rail is highlighted. Open cave mouths carry Sarah and the cart into the next section; tracks stop before regular doors at a safe landing so Sarah can get out and enter on foot.
3. **Two possible routes and retry loop.** Delivery Hall has kiln vents, platforms, teacups and the first moving Prickle. The Abandoned Spur has ledges, a hidden bridge Dab can reveal, Scoop’s old toolbox, supplies, and a buried cache. Open the toolbox at the far end to discover Scoop, a named shovel buddy. Equip him with E or from the Buddy pocket, then Q digs or swings; F remains a shortcut. Both routes lead to the door junction. Each also has a Track Return tunnel: explore to its far-end trampoline to pop back to the beginning of the freight track, with a cart waiting to try the other branch. This loop is repeatable. Teacups take two ordinary hits and moving Prickles take three Nib hits. Hits reverse enemies rather than pausing them.
4. **Visitors and Staff.** Only the door signs label these choices; there is no instruction printed across the room. Visitors reaches the clerk, raised behind his desk so he is visible. It has no route into Staff, including for older saves with a previously revealed exit. Return to the junction and enter the Staff door. The studio requires a personal Ball of Clay, without consuming it. Buy one at the Clay Store, or use Scoop on the pile beside the entrance. Each attempt has a 20% chance to find workable clay; unsuitable material leaves this entry pile available to try again. The potter at the door explains both options. Telling the clerk about the stolen door grants the studio service passage as a later shortcut. Once you have the shovel, a third maintenance doorway can also be dug open.
5. **Staff studio and freight line.** Save, make your proof mug, or buy clay/pots. The potter gives directions to Scoop’s toolbox if you missed him; she no longer hands out a shovel. The next studio door and service passage require a finished Handmade Mug as proof you are a potter. A second freight fork runs through the staff area: Q selects Clay Diggings or the supply room. Supply rooms and the diggings have their own return-tunnel access to repeat the staff track. Carts stop at soft clay walls so you can dig, then drive on. Regular room doors always require getting out first.
6. **Proof of pottery: make a mug.** Use the round pottery wheel; there is no wheel-board choice or square option. The first clay lump is free. Hold Space to pull the walls and Enter/click to finish. Trim the foot at the bench with three timed presses, choose a handle, then fire the mug in the studio kiln for at least 25 seconds of active play. You can remain in the studio while it fires. Return to collect it. Space actions show an exclamation mark above Sarah. Esc/X exits the pottery activity.
7. **Clay diggings and hidden features.** Three Scoop swings open each pale wall. Ordinary digging has a 20% chance to yield workable clay; most dirt is too gritty or the wrong blend for pottery. Mounds contain supplies, and teacups guard the paths. Hidden Dab discoveries are invisible except for a small sparkle, rather than full outlines. Gray objects, where used, regain their color. The old freight sign stays removed.
7a. **Directional clay mine.** The cave route now enters a cutaway digging section before the gallery. Climb down at the timber entrance with Space, or use Scoop nearby. Arrows/WASD choose a direction and move through open tunnels; **hold a direction + Q** with Scoop to excavate continuously. Scoop thrusts down, up or sideways into the selected clay instead of swinging forward. Blue-gray bedrock cannot be dug. Carve your own route around the stone walls, find two buried supply pockets, and reach the blue lift on the far side. Three teacups roam the opened tunnels: Scoop can bonk an adjacent cup, while Nib reaches farther. Workable-clay seams have a 20% quality chance; ordinary tunneling does not fill the inventory with clay. Ride the lift with Space, then enter the gallery door on foot. The entrance can be climbed back out, and R returns to the surface without healing. Save at the surface block to retain cleared tunnels, opened supplies and defeated cups. Use **ADMIN CHEATS ONLY → 2-2: directional clay mine** to test it directly.

8. **Gray Glaze Gallery.** No gallery title appears at the top of the screen. Dab and Reel notice the gray glaze pouring over the drawings. The visible first valve closes with Space. Three consecutive fragile-floor sections follow. Reel can hook each overhead ring with Q from either bank to cross safely. Walking onto a section collapses it into its own pit with three teacups. Beat them to reveal a trampoline, then bounce back to that crossing's left bank and use the hook. Cleared pit fights remain cleared; each pit's trampoline stays available. After the third crossing, Reel can close feed B with the chain. Stopping both feeds stops the vents and reveals the pictures.
9. **Deep cart line.** Another Q-controlled fork offers the kiln route or supplies. The lower branch has a freight store and its own repeatable return tunnel. The two moving Prickles warn with an orange mouth before spitting low fireballs. Jump over the shots on foot; carts block them and smash the enemy for normal credit. The upper route reaches the approach to the boss; it too has return-tunnel access. You can reverse before a cave transition, or use a return trampoline after choosing a branch.

10. **Burrower's approach.** Cross the last platforms, read the sketch of the yellow spade-shaped tail, and save before entering the chamber.
11. **Kiln Burrower.** Watch the moving earth, then dodge the warning mound and erupting jaws. Scoop is equipped on entry. Q damages only the connected yellow spade-shaped tail, once per opening/pass; F remains a shortcut. The tail stays exposed for four seconds after a bite. The head and hard digging legs cannot be damaged. The digging legs warn before rising. Every third cycle, its back lifts three moving rail platforms that Sarah can jump onto and ride. The boss has eight health and a visible health bar.
12. **Door storeroom.** The way home is folded up here, and its color is back now that the kilns are fixed. Recover it, then choose to go home, revisit the studio for your mug, or keep exploring. The studio service cart allows a return trip before leaving. Save Blocks preserve the current health value; they do not heal. Back on the second floor, Dab and Nib celebrate the orange door (it gets a ✓ LEVEL 2 sign).
13. **Back in town (barn errand and Pottery Degree).** The Kiln Burrower coughs up a **Pottery Degree**. In town, the Potter has a POTTERY stall left of the mug stand: show her the degree for a Pot, and her stall becomes a clay shop. The Undertown fossil now also gives a **Dino Bone**. Give it to Waffles at the lake (after you've fed him Dog Food) and he unlocks the **red barn past the ladder tree** on the first road, where Gobble the turkey lives. Progress shows in Pockets → Hints. Admin: **Return home after Chapter 2-2**.
14. **Back in town.** Keep the shovel. In Undertown, equip Scoop and use Q three times (or F) near the exposed dinosaur fossil to uncover a permanent fossil keepsake and 30 coins. Inventory pockets now have additional pages, so the new keepsakes remain visible when you own more than twelve different items. Use the page arrows or Page Up/Page Down.

The draft extends well beyond 2-1’s 10,500 world units, with added staff tracks, three gallery pits and optional return tunnels. This is a layout comparison; play time and difficulty still need Sarah's feedback. Room progress, defeated enemies, dug walls, conversation choices, mug state, fossil, and the boss outcome are saved at Save Blocks. R returns to the current room entrance without healing; death restores the last actual save. Older saves remain supported.

Verified locally in a browser: both main route branches, conversation and digging shortcuts, cart riding, ordinary cave jumps, movable boss platforms, pottery stages, tail-only damage, return home/fossil, old-save loading, and current-health saving. Existing clay-store exit, recipe, and pottery-enemy checks also pass. This playable draft is published from the repository main branch.


The current playtest also verifies Scoop's named-buddy discovery and equipment, the 20% clay-quality check and retry pile, personal-clay entry, the full required mug workflow, same-room firing, legacy shovel-save migration, fireball damage/dodging/cart protection, and the first gallery valve without Dab. Cart, three-pit, and return-tunnel checks remain in the local playtest scripts.

The [Chapter 2-2 review](CHAPTER_2_2_REVIEW.md) records the latest combat/progression findings, corrections and validation. Admin shortcuts now include Scoop’s discovery, the staff track, gallery crossings and the Burrower.

Scoop’s ground-pile and fossil animations now thrust downward; clay walls use a sideways thrust, the mine supports all four directions, and the Burrower keeps the separate combat strike. Verified a complete mine traversal with both pockets, the lift, continuous held digging, stone blocking, cup combat, terrain persistence and current-health saving.

## Where the game lives

The designer / rainbow-doors story is built into this version. The published game on GitHub Pages ([play](https://ssukin.github.io/art_game/)) is only updated when Sarah says to publish. For design rules, story and characters, see `GAME_GUIDE.md`.


## Art pass (2026-12-27)
The whole game now has softer, shaded paper art: wood grain floors and furniture, textured walls, layered soil and grass outside, detailed houses, stone and brick interiors, and a redrawn bedroom. Gameplay and where things stand are unchanged.

## Restored updates (Dec 27)

- **Take your painting.** At the easel in Sarah's bedroom, choose **Take it with me** to put **Sarah's Painting** in your Pockets. The Registrar enters it (and you can still enter a clay piece too). If you register without it, Sarah realises she left it at home.
- Fewer bottom-of-screen messages: only item gets, saves and locked or blocked hints. Losing health shows a shake, never text.
- Judging can't start until Prickles is dealt with. The balloon dog no longer leaves a second copy behind.
- Doors take one Space press.
- Trees drop exactly 2 apples on the first shake.
- The little flowers in the festival grass are gone (they flickered as the screen scrolled), and no other ground details flicker.
- The town is never grayed out after Level 1. Only the brief gray flash after judging remains, and the color comes fully back.
- No bottom-of-screen text when Sarah gets hurt; the shake shows it.
- Every seller uses the same pop-up shop window as Odds & Ends: Polly at Paws & Claws (Dog Food, Bait ×3), Inka (Balloons), the 2-1 villager and the Clay Store (Ball of Clay, Pot).

## Playtest round (Dec 27, afternoon)

- Every tree is drawn the same crisp way, and each apple tree shows 2 apples that look like the ones that drop.
- The bedroom and the first road have calmer backgrounds.
- Words appear only on signs and shop signs, not on crates, props or backgrounds.
- Story lines no longer describe what's on screen or explain things you can already see how to do.
- Sarah's face no longer has a teal dot.
- Level 2 backgrounds are calmer: small pot stacks, a faded far village, softer brick walls. 2-2 room names fade after a moment.
- **New in 2-1: the shelf drop.** Just before the delivery road, a pit is crossed only on shelves that swing down if you stand too long, ending on a cracked plank. A hanging pot with a coin sits above the third shelf.
- Houses are redrawn with rounder shapes and less decoration (no flat shutters). The lighthouse, its doors and the shipwreck in Level 1 are redrawn, and the floating coral in the water is gone.
- Level 1 is in full color from the start (no whole-scene graying anywhere; single gray things are still used on purpose). The lamp's glow and beam are the payoff.
- The teapot gang fight fills exactly one screen in front of the Clay Store, with a brick pillar and flag marking each edge.
- New Save Block in 2-1 on the near canal bank, before the ferry.
- New secret in 2-2: a low squeeze under a boulder at the start of The Clay Diggings. The Breakfast Plate Recipe glows inside; crawl in (hold Down) to take it. Breakfast Plate = 2 Fresh Eggs + 1 Turkey Bacon (+6 health). Turkey Bacon comes later with farming, so the cooking window marks it "Bacon comes later".
- 2-2's cart and mine hints are now picture cards (key caps and small drawings) instead of sentences.
- 2026-12-28: barn errand (barn past the ladder tree, Gobble the turkey, Waffles asks for a bone after the dog food, Dino Bone from the Undertown fossil, barn interior), Pottery Degree from the Kiln Burrower handed to the Potter's new POTTERY stall, Hints-page errand tracker, admin cheat for the return home after 2-2. Design review of 2-2 in `CHAPTER_2_2_REWRITE.md`.
