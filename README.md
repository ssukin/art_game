# Sarah and the Fading World
### Official Player's Guide

> *On festival morning, the sky tears open, a flower turns gray, and a paintbrush wakes up in the designer's old chest. Six rainbow doors appear above town. Only one girl and her little buddies can bring the color home.*

A paper-craft adventure platformer for the browser. Everything you see is cut paper drawn in code: one HTML file, no downloads.

---

## Contents
1. [Getting started](#1-getting-started)
2. [Controls](#2-controls)
3. [How the game works](#3-how-the-game-works)
4. [Walkthrough: Level 0, Home and the Road](#4-level-0-part-1-home-and-the-road)
5. [Walkthrough: Level 0, The Festival Fiasco](#5-level-0-part-2-the-festival-fiasco)
6. [Walkthrough: Level 1, The Watercolor Coast](#6-level-1-the-watercolor-coast)
7. [Back in Town (the hub)](#7-back-in-town-the-hub)
8. [Walkthrough: Level 2, Chapter 2-1, The Road to the Clay Store](#8-level-2-chapter-2-1-the-road-to-the-clay-store)
9. [Walkthrough: Level 2, Chapter 2-2, The Kilns](#9-level-2-chapter-2-2-the-kilns)
10. [Walkthrough: Level 2, Chapter 2-3, The Master Kiln](#10-level-2-chapter-2-3-the-master-kiln)
11. [After Level 2: the Barn Errand and the Potter](#11-after-level-2-the-barn-errand-and-the-potter)
12. [Shops, cooking and trading](#12-shops-cooking-and-trading)
13. [Field guide: fish and creatures](#13-field-guide-fish-and-creatures)
14. [Saving, health and XP](#14-saving-health-and-xp)
15. [Admin cheats](#15-admin-cheats)
16. [Development notes](#16-development-notes)

---

## 1. Getting started

Open `index.html` in a desktop browser. The published build lives on GitHub Pages ([play](https://ssukin.github.io/art_game/)) and only updates when Sarah says to publish. Design rules, story and characters are in `GAME_GUIDE.md`.

**The story so far.** On festival day the town's **designer**, the person who drew every color and every curly roof, passes away. That's the moment the sky tears. Without a designer, the color on each page of the world starts to fade. A new second floor appears above the festival with **six rainbow doors**. Each door is a trial, and whoever passes all six becomes the new designer. **Nib**, the designer's own pencil, fell from the sky to wait for that person, and he picks Sarah.

**Bringing color home.** Every door gives Sarah a **buddy** and a **skill**, and its final boss drops a **Rainbow Star**. Each star has a matching **podium** in town (they all look alike, with a star-shaped slot rimmed in that color), always somewhere only the new skill can reach. Place the star, choose a color for that corner of town, and its stripe of the rainbow over the plaza lights up. The town itself always stays in full color.

| Door | Level | Buddy and skill | Star and podium |
|---|---|---|---|
| Red | 1: The Watercolor Coast | **Reel**: fishing, hooking rings | **Red Star** (from The Blot): up the old oak by the lake, by Reel's gold rings |
| Orange | 2: The Clay Store and the Kilns | **Scoop**: digging | **Orange Star** (from the Kiln Burrower): on top of the old stone chimney in the plaza |
| Yellow, green, blue, purple | Coming later | | |

---

## 2. Controls

| Key | Action |
|---|---|
| **A / D** or **← / →** | Move |
| **W** or **↑** | Jump; climb up ladders |
| **↑** while sliding on a wall | **Wall jump**: kick off to the opposite wall (from Chapter 2-1) |
| **S** or **↓** | Climb down; crouch; **crawl** through low gaps (hold and walk) |
| **Space** | Talk, open, read, go through doors (one press); advance dialogue |
| **Space** beside an apple tree | Shake it, any time and from the very start. The first shake drops **2 Apples** (+2 health each); later shakes may drop a Branch, a Smudge, or nothing. Taking the ladder from the first tree shakes it too. |
| **Q** | Use your equipped buddy |
| **E** | Swap buddies |
| **I** | Sarah's Pockets (inventory) |
| **R** | Return to the last checkpoint (this never saves) |
| **Arrows + Space** | Pick an answer in a conversation |

A pink **!** above Sarah means there's something to do. The on-screen Activate button works like Space, and clicking the screen advances dialogue.

**Playing on a phone or tablet.** Tap **📱 Touch controls** next to the title. On-screen buttons appear: a cross pad (◀ ▶ to move, ▲ to jump or climb, ▼ to crouch or climb down), **Space**, **Q Buddy**, **E Swap**, and a top row with **Pockets**, **Back** (Esc), **↺ R** and **✕** to hide them again. ▲ is jump: slide your thumb from ◀ or ▶ up onto ▲, or press the corner between them, for a running jump with one thumb. You can also hold buttons with both thumbs at once. Turned sideways, the buttons sit on top of the game and the game fills the screen; held upright, they sit under the game like a handheld. In a shop window, E flips between buying and selling. When the speakeasy asks for the password, the phone keyboard opens by itself (or tap **⌨ Type**). Tapping the game screen still picks dialogue answers and shop items. The game remembers whether you had touch controls on.

**Your buddies (Q)**

| Buddy | Found | What Q does |
|---|---|---|
| **Dab**, a paintbrush | The designer's chest in Mrs. Maple's house, Level 0 | Paints faded or hidden things back into view. Hidden doodles pop into coins. |
| **Nib**, a pencil | The festival | Jabs. Flips shelled enemies; the only way to hurt Prickles. |
| **Reel**, a fishing pole | The shipwreck, Level 1 | Casts a line, and **hooks any ring**: a ring overhead swings you, a ring across a gap pulls you over, a ring on something that moves pulls it to you. |
| **Scoop**, a shovel | The Abandoned Spur, Chapter 2-2 | Digs **down** into red clay (Q, Scoop equipped): patches in the floor, the mine's clay plugs, pits for the Burrower, and the Undertown fossil. Red clay is the only ground you can dig. |

---

## 3. How the game works

- **The town is the hub.** Level 0 has two parts, home (Part 1) and the festival (Part 2). The six doors on the festival's second floor are the spokes, and they open in rainbow order.
- **Save Blocks are the only saves.** Saving doesn't heal. Running out of health shows **"Sarah crumpled up!"** and reloads your last Save Block save. Everything since then is lost, so save often.
- **Pockets** (I) has five tabs: **Items**, **Key Items**, **Buddy**, **Journal** (creature pages and XP) and **Hints** (your current goal, a checklist, and any side errand you've started).
- **Hints are pictures, not paragraphs.** Signs show a drawing of the trick. Story lines move the plot, and the screen shows you the rest.
- **Mechanics come back.** Whatever you learn in one place returns later in a harder or combined form, so keep your tricks in mind.

---

## 4. Level 0, Part 1: Home and the Road

**Objective:** Find out why a gate appeared overnight, and get to the festival.

1. **Bedroom.** Open the wardrobe and walk into the **Health Potion** and **Road Chest Key**. At the easel you can **take your painting** for the art contest. The bed is bouncy.
2. **Outside.** A locked gate has appeared at the far left. Head right.
3. **The road.**
   - The mailbox holds a letter from the Festival Committee.
   - A flower says the fountain is spraying the wrong way.
   - The Road Chest Key opens the chest for a **Turnip**.
   - **Jump into the fountain's stream** to ride it up to **Designer's Chest Key**.
   - A Save Block sits by the road.
   - Another flower gives 3 coins.
4. **Secret:** climb the crates onto Mrs. Maple's roof for the **Festival Pin** (it gets you into the festival free).
5. **The storm.** Past Mrs. Maple's house, lightning tears the sky. A flower at the end of the road turns gray, and ink **Smudges** appear. Stomp them.
6. **Dab.**
   - Take the **ladder** leaning on the apple tree to Mrs. Maple. She props it on her shelf.
   - Climb up and open the designer's chest with the key. **Dab** pops out.
7. **Color returns.** Equip Dab, stand by the gray flower and press **Q**. The flower gives you the **Town Gate Key**. Unlock the gate at the far left to finish Part 1.

**Don't miss:** past the ladder tree stands a **red barn** with a locked door and a turkey named **Gobble** in the pen. You can't get in yet (see [section 10](#10-after-level-2-the-barn-errand-and-the-pottery-degree)).

---

## 5. Level 0, Part 2: The Festival Fiasco

**Objective:** Register, enjoy the festival, and find out what's wrong with the sky.

**The orchard and registration**
- The hedge arch is open. (The rainbow color blocks moved to the bottom of the 2-3 Clay Mine.)
- Four apple trees (shake them with Space for 2 apples each) and a path to **the lake**, where a tree hides 5 coins.
- The Registrar charges 5 coins, or nothing if you're **wearing** the Festival Pin (Pockets → Key Items → Wear).
- You can also bargain once: guess her favorite color. **Cyan** gets you in free (she's a CMYK girl).

**Main path**
1. **Arrive.** Townsfolk recognize Dab from the old stories. Mr. Umber says "today of all days" and won't explain.
2. **The art contest (optional).**
   - Enter your painting, a clay piece from the Clay Corner, or both.
   - Taking part earns a 20-coin "for trying" award.
3. **Free Mr. Biscuits.** The cat's head is stuck in the jungle gym. Sneak a curl of Brie's butter swan (2 Butter Pats) and grease him free.
4. **The butter chase.**
   - Brie wants her butter back. Jump the crates, or duck behind them (hold Down).
   - Say "Sorry." when she catches you. Refuse twice and you get a buttery slap.
5. **Nib.** Dab's Q by the art-supply stand reveals a doodle staircase up to **Nib**.
6. **Prickles.**
   - A spiky creature blocks the stage. You can't jump on him or over him.
   - Two **Nib** jabs move him along.
7. **Results.** Juniper wins with "Our Town, in Color."
8. **The finale.**
   - KRAKA-THOOM. The festival flashes gray as six Smudges soak up the color. Stomp or jab them all.
   - Mrs. Maple explains the designer and the doors, then ties a **balloon dog** to your backpack.
   - One hop floats you to the second floor. A Save Block waits before the **red door**.

**Around town (optional)**
- **The lake:** Waffles the dog guards the chicken coop and dreams of dog food. Nobody has a fishing pole to spare yet.
- **The hole and Undertown.**
  - Dab restores the hole's faded sign. Fall in to reach **Undertown**: a bar (grab the **Town Map**), the Grimy Grotto, a closed studio, shops, and a dinosaur skeleton stuck in the dirt.
  - A trampoline bounces you back up.
- **Balloons and the sky.**
  - Inka sells balloons (5 coins) that double your next jump.
  - The **Library roof chest** holds a Turnip, the **Cheese Recipe** and 15 coins.
  - From the roof, coin clouds lead to a one-time **fairy**: +5 max health and a full heal.

---

## 6. Level 1: The Watercolor Coast

| | |
|---|---|
| **Door** | Red |
| **New buddy** | Reel (fishing, hooking rings) |
| **Boss** | The Blot, a giant ink squid |
| **Bring home** | The Red Star |

**Objective:** Relight the lighthouse with three gems (Red, Yellow, Blue, the primary colors) so the coast keeps its color.

### 1-1: The Watercolor Coast
1. **The beach.**
   - **Marina** the hermit crab trades **3 Seashells for the Shell Shield**, which blocks the next 2 hits.
   - Dab's Q paints hidden **Seashells**, coins, and the **Heart Necklace** (the **Red Gem**) back into the sand.
2. **The Tide Flats.** The tide goes out for about 6 seconds, then rushes back. Run while it's out, or wait on the tall rocks. Getting caught costs 1 health. Treasure hides out here too.
3. **The hidden dock.** It has faded away. Dab paints it back. Mind the gulls.
4. **The shipwreck.**
   - The chest on deck is **Reel**. He explains the lamp needs three gems, and the ring rules.
   - Fish off the stern for a few **Sea Perch**, then the **Blue Gem** (it always turns up within 5 catches).
5. **The hoop swings.**
   - A gray sign becomes a picture with Dab: a line hooking a hoop.
   - With Reel, **Q** at a hoop to swing; **← →** pump the swing; **Q** again to grab the next hoop.
   - **↑** lets go and you fly with the swing's speed and direction, so time it at the front of the swing. **↓** drops.
6. **The mid-air hoop.** Jump at the hoop over the pit and press **Q in the air**.
7. **The far rock.** Face the ring across the water and press **Q** to pull yourself over (a mooring post brings you back).
8. **Crates and gulls.** Hop the floating crates while two gulls swoop.
9. **The drawbridge.** **Save Block** here. Hook the ring at the top of the raised bridge to pull it down, then cross.

### 1-2: The Gray Lighthouse
1. **The climb.**
   - Moving platforms, and **cracked shelves** that crumble a second after you land (they grow back).
   - Ink drips fall from above. About 1 in 10 becomes a Smudge.
2. **The windows.** Three colored windows line the climb: **yellow, red, blue** from the bottom up. **That bottom-to-top order is the lamp order**, the same every game.
3. **The Yellow Gem.** Above the big landing, a painted-over nook on the left: ride the lift, cross a crumbling ledge, and stomp a path through the Smudges on the moving bar. Dab reveals the gem.
4. **Before the boss:** a Health Potion and a **Save Block**.

**Boss: The Blot**
- Jab its tentacles with **Nib** when they slam down. A slam on Sarah costs 2 health.
- Watch the shadows of falling ink drops.
- **Stomp its head** when it rises over the rail.

**The lamp.**
- Place the gems in window order. The coast lights up in sunset color.
- A wrong order just pops the gems back out.
- Beating The Blot drops the **Red Star** from the sky. Light the lamp, then step into the beam to ride home.

**Creatures:** Sidecrabs (stomp only when their claws are down), Gulls (steal a coin, so hit them while they're low to get it back), Hermit Smudges (jumping on them just bounces you off; jab with Nib to flip, jab again to beat).

**Replay:** the red door can be replayed with the coast already restored.

---

## 7. Back in Town (the hub)

**Coming home**
1. The beam drops Sarah out of the red door. **Gus's fixed elevator** brings her down, and Gus welcomes her home.
2. **Mrs. Maple** sees the **Red Star** and hints that its podium is up in the tall old oak by the lake (Reel's rings get you there). Placing it lights the red stripe over the plaza and **unlocks the orange door**. Talk to her again and she points to the orange door.
3. **Quill** outside the library shows **The Great Sketchbook**: one page back in color, five still fading.

**Place the Red Star.** Its podium sits on a branch of the tall old oak by the lake, left of the chicken coop. Equip **Reel**, stand under the gold ring on the rope (between the dog and the apple tree) and press **Q**: Reel pulls you onto the coop's ridge. Press **Q** again under the ring in the oak's leaves to reach the branch. Press **Space** at the podium and pick a flag color for the dock. The red stripe of the rainbow over the plaza lights up.

**What's open now**
- Shops with an **OPEN!** sign can be entered: walk to the counter and talk.
- **Fishing at the lake** works now that you have Reel. **Bait** makes bites faster and rare fish more likely.
- **Waffles** will trade 3 **Fresh Eggs** for **Dog Food** from Polly. Then he mentions he'd love a really big bone...
- **Undertown:**
  - **Lost & Found** (the Old Sketch).
  - **Arcade**: Stop the Smudge, 1 coin a game.
  - **Alchemy**: Madame Fizz's potions.
- **Nutty Nancy**, a squirrel in a purple party hat, wanders the plaza between the bakery and the library. Say yes when she offers some truths. Every one of them is true.
- **Secret: the Whisker Lounge.** In Polly's pet store, walk past the counter to the back door and knock. A voice asks for the password. (Hint: ask Nutty Nancy.) Inside are a cat on piano, a dog on drums, a goldfish bartender and a chest with **30 coins**.
- Still closed: the Grimy Grotto and the mysterious gate.

---

## 8. Level 2, Chapter 2-1: The Road to the Clay Store

| | |
|---|---|
| **Door** | Orange |
| **Goal** | Reach the Clay Store and pick up Inka's order; find out why every glaze has gone gray |
| **Boss** | The Teapot Gang |
| **New move** | **Wall jump** |
| **Mechanics** | Tipping shelves, cracked planks, rolling clay, crawling, Reel's ferry, wall jumps |

**Objective:** Cross the pottery village to the Clay Store.

*Gray glaze drips from the pots all the way up the hill. Something is wrong at the kilns.*

1. **The landing.**
   - The door marked TO TOWN takes you home (until the end of 2-1).
   - **Secret:** walk left past the edge for a chest with 20 coins and a Health Potion.
   - Talk to the villager by her drying rack. She sells clay and pots in the shop window, and one answer hints at the secret.
2. **The fork.**
   - Dab restores the faded sign.
   - Just past it, peek through a gap in the brick wall at a chest you can't reach... yet.
3. **The pottery yard.**
   - **Tipping shelves** swing down about a second after you land.
   - **Cracked pots** break when you stomp them or bump them from below (some hang from hooks, some hold coins).
4. **The narrow passage.** Clay Creatures patrol under crumbling ledges. Stomp them or jab with Nib.
5. **The shelf drop.** A pit crossed only on tipping shelves, ending on a cracked plank. Keep moving. Bump the hanging pot above the third shelf for a coin. **High road:** from the highest tipping shelves in the yard, jump right onto the long wooden beam overhead and walk across the top.
6. **The bump in the road.** The ground shakes, and a mound races along under the road. If it passes right under your feet, it pops you into the air. It turns up twice more on the way to the store.
7. **The rolling clay road.** A light blinks, then a clay ball rolls downhill. Wait on the **shelters**, then dash. At the bottom, cross the **collection pit** on cracked planks.
8. **Secret: the hidden pottery nook.**
   - Pink footprints lead under a shelter. **Hold Down to crawl in.**
   - Dab colors the picture on the wall. Swap the pots on the table (Space) to match it.
   - A doodle staircase appears up to the walled chest: **10 coins, Bait ×3 and the Soup Recipe**.
9. **The canal.**
   - **Save Block** on the near bank.
   - Reel hooks the ferry's ring to call it, then hooks the hoop across to pull you over.
   - Gulls swoop while you ride.
10. **The far bank.** A fishing dock with its own fish, coins under the steps, and a faded staircase for Dab.
11. **The uphill route.** Crumbling slabs over a deep pit, then a wide landing with clay creatures.
12. **The wall-jump chimney.** A brick wall too tall to jump blocks the landing. Walk under the hanging wall beside it, then jump, and while you slide against a wall press **Up** to kick off it to the other wall. Zigzag up and over. The little picture sign shows the move. Then the **uphill lane**, where the clay rolls toward you.
13. **Boss: The Teapot Gang.**
    - You broke too many of their pottery cousins on the way up, and they want revenge.
    - The fight locks to one screen, with a brick pillar and flag at each edge.
    - **Teacups** run, then leap into a **slam with a shockwave**: jump it.
    - The **Teapot** walks and blows **steam** from its spout: get behind it.
    - The Teapot takes 7 hits and the Teacups take 5.
    - *Talk your way out?* Deny it twice and blame "the person at the beginning of the floor," and the fight waits until after the store.
14. **The Clay Store**, a big teapot with a door in front and harmless smoke puffing from its spout.
    - Ask the shopkeeper what turned everything gray, shop, and use the **Save Block** inside.
    - When you leave, the ground shakes again. Down at the landing, **the Burrower bursts out of the ground and swallows your door home.** The Shopkeeper explains: it's been chewing the glaze lines under the kilns. **Chapter 2-1 complete!**

**Creatures:** Clay Creatures (2 XP), Teacups (two hits: crack, then break), Teapots (gang only).

---

## 9. Level 2, Chapter 2-2: The Kilns

| | |
|---|---|
| **Goal** | Follow the Burrower under the kilns and prove you're a potter |
| **New buddy** | **Scoop** the shovel (Q digs) |
| **Mechanics** | The cart and track switches (Reel), digging red clay, the pottery wheel, swinging on Reel's rings, slippery glaze |

**Objective:** Follow the tunnel to the Master Kiln. Only a potter can open its door.

1. **The Working Kilns.** A Save Block by the entrance. The cart is tipped over and missing a wheel.
   - **The prize wheel** has a **Wheel Keeper** who gives every visitor one free spin: coins, an apple, a ball of clay, a cranky teacup, or nothing.
   - **Puzzle:** the cart needs a wheel. Look at the prize wheel's center: it's the same gold ring Reel hooks everywhere else. Hook it with **Reel** (Q) and the wheel pops off, rolls over and snaps onto the cart (a jab from **Nib** knocks it off too). The cart's wheels have the same rim. Then Reel pulls the cart upright.
   - **Watch the floor.** Further along, the floor shows little paper tears. Step on it and it gives way into a deep pit with only the rails across. The cart is the only way over, and it rolls straight on into the Freight Tunnels (no door in between).
   - Ride it: jump in, Left/Right (or A/D) to drive, Up jumps out, Down steps out. The picture hint above shows all four. The cart smashes teacups.
2. **The Freight Tunnels.** While riding with Reel equipped, Q flips the track switch. Pick the low track or the high track before the fork. Neither is labeled: explore and find out where they go.
3. **The Abandoned Spur** has **Scoop** in an old toolbox at the far end (plus a buried cache and a Dab bridge). The **Delivery Hall** has kiln vents and a moving Prickle. Both lead to the junction, and Track Return tunnels let you go back and try the other one.
4. **The Two Door Junction.** The Staff door needs your own ball of clay. Equip Scoop and press Q on the **red clay** patch by the entrance. (Or buy clay at the Clay Store.) A second red clay patch further on digs down into a hole to the Clay Diggings, once you've made your mug.
5. **The Pottery Studio.** Make your **Handmade Mug**:
   - **Step 1, the wheel:** hold Space to pull up the walls, then Enter.
   - **Step 2, the bench:** trim the foot by pressing when the marker passes the gold zone at the front (three hits), then pick a handle (round, heart or gloriously crooked).
   - **Step 3, the kiln:** put it in. **It fires while you go on**, and the Potter hands it to you at the Master Kiln.
6. **The Staff Freight Line and the Clay Diggings.** Another track switch. In the Diggings, dig the red clay patches for buried supplies. Riding a cart through the low squeeze, Sarah ducks.
   - **Secret:** right at the start, a low squeeze runs under a boulder. The **Breakfast Plate Recipe** glows inside. Hold Down and crawl in.
7. **The Gray Glaze Gallery.** Gray glaze runs over the paintings and pours from two pipes into **slippery puddles** (you slide, so stop early).
   - Hook the **red valve wheel** (gold ring) with Reel to shut the first pipe; its puddles dry up.
   - Three torn floors give way if you step on them. Each has **two swing rings**: Q to grab the first, ← → to pump, Q at speed to grab the second, then **↑ to let go** at the right moment and fly over.
   - Fall in and you land in a fight below: first two cups and a big cup, then two teapots and a big teapot, and at the third drop the **whole teapot gang** with steam vents and rolling clay balls (stand on the platforms). Win and the camera shows a trampoline dropping in to bounce you back up.
   - At the far end, Reel pulls the second pipe's chain. The puddles dry and the paintings get their color back.
8. **The Master Kiln.** A Save Block, and the **Potter** is waiting with your fired mug. The giant round door has a padlock and a mug-shaped hollow. **Show it your mug**, the padlock drops and it swings open. **Chapter 2-2 complete!**

---

## 10. Level 2, Chapter 2-3: The Master Kiln

| | |
|---|---|
| **Goal** | Catch the Burrower and win back your door |
| **Boss** | **The Kiln Burrower** |
| **Mechanics** | Digging down into red clay (mine plugs, pits, pillar footings, the peg), wall jumps, tipping shelves, cracked planks, slippery glaze |

1. **The Clay Mine.** A huge rock wall blocks the surface. Equip Scoop and dig the **red clay** by the timber frame to drop into the mine.
   - Three earth floors, each with one red clay plug: stand on it and dig down to the next floor. Teacups and teapots patrol each floor; stomp or jab them as usual.
   - A red clay patch at the bottom hides supplies. The ladder by the entrance climbs back out if you need to.
   - **The Burrower hunts you.** A moving bump follows you along whichever floor you stand on. If it catches you standing still, it rumbles and bites up (1 health). Keep moving, and dig while it's away.
   - A **cracked gray stone** in the second floor is too hard for Scoop. Stand on it, let the bump come, and step away as it rumbles: the bite breaks the stone open (15 coins and a Health Potion).
   - **The lift is missing.** At the bottom, use Dab on the faded sign to see a rainbow, then bump the six color blocks from below until they read red, orange, yellow, green, blue, purple. The **blue lift** appears and switches on; ride it up past the rock wall. (On the bottom floor the bump only patrols back and forth.)
2. **The Kiln Flue.** A tall brick chimney to climb, with a **Save Block** at the bottom.
   - Two **tipping shelves** (don't linger), then a ledge, then two **cracked planks** with paper tears (keep moving).
   - The **wall-jump chimney**: kick back and forth up to the next ledge (watch the teacup up there).
   - Two more tipping shelves, two ledges, and the opening at the top.
   - Coins all the way up.
3. **The Burrower's Approach.** Save, and read the diggers' sign.
4. **Boss: The Kiln Burrower** (6 hits)
   - The doors padlock shut until it's beaten. The arena floor is red clay, with two slippery glaze puddles.
   - **Phase 1, the pit trap.** It tunnels toward you as a moving bump, then bursts up where you stand (cracks warn you first; run). **Dig a pit** with Scoop in its path (Q on the floor, up to three at a time). When it crosses a pit, it gets **stuck**. Strike its **head or yellow tail** with Scoop (or Nib). Do it three times.
   - **Half health: it gets angry.** It bursts up and roars, then climbs onto a gray stone slab held up by **two stone pillars** and a chain tied to a **red clay peg** up on the right. It throws fireballs and rolling clay balls in turn: jump them. Dig down into the **red clay footing** beside each pillar (three digs each) until it tips, then **wall-jump up the chimney** and dig down through the peg in the ledge.
   - **The crash.** Down comes the slab and **stuns** it. Strike its head or tail while it's dazed to finish it. If it gets back up first, it sends decoy bumps along the floor (the real one shows its yellow tail tip) and keeps throwing clay balls.
   - It coughs up your **Folded Door**.
5. **The door home.** The camera pans to the left of the arena, where the Folded Door unfolds on the clay floor. One Space press takes you home, and Dab and Nib celebrate the orange door (it gets a ✓ LEVEL 2 sign).

**Creatures:** Teacups (two hits), moving Prickles (three Nib hits; jump their fireballs), the Kiln Burrower (12 XP).

---

## 11. After Level 2: the Barn Errand and the Potter

**Place the Orange Star.** The Burrower drops it before it coughs up your door. Its podium is on top of the old gray stone chimney in the plaza, between the Pottery stall and Chef Crumb's kitchen. Equip **Scoop** and press **Q** on the red clay mound beside the chimney, then press **Space** to climb down the hole. You come up inside the chimney: **wall-jump** up (press ↑ as you touch each wall) and land on top. Place the star and pick the pennant color. The orange stripe lights up. (The Handmade Mug stays in your Pockets as a keepsake.)

**The Potter**
- The **Potter** from the kilns has followed the clay to town and set up a **POTTERY** stall left of the old chimney. Her stall is a clay shop from the start.
- The yellow door upstairs stays locked until the Orange Star is on its podium.

**The Barn Errand** (tracked in Pockets → Hints)

| Step | Where | What happens |
|---|---|---|
| 1 | First road, past the ladder tree | The barn is locked. A turkey struts in the pen (it doesn't talk). |
| 2 | Lake coop (hub) | Give **Waffles** Dog Food. He gives 3 Fresh Eggs and asks for a giant bone. |
| 3 | Undertown (after Level 2) | Equip **Scoop** and dig out the dinosaur: the **Dinosaur Fossil**, 30 coins and a **Dino Bone**. |
| 4 | Lake coop | Give Waffles the bone. (He won't take it before the dog food: "dinner before dessert.") He unlocks the barn. |
| 5 | The barn | Chickens, hay and farm tools. **Farming is coming in a later update.** |

---

## 12. Shops, cooking and trading

**Every seller uses the same shop window:** pick an item, set the quantity with **+ / −**, check the total and your coins, then Buy (or Back / Leave).

| Shop | Where | Sells |
|---|---|---|
| **Odds & Ends** (Mr. Tally) | Festival entrance | Health Potion 12, Turnip 8, Butter Pat 4, Cheese Wedge 8. **The only shop that buys.** |
| **Paws & Claws** (Polly) | Festival | Dog Food 4, Bait ×3 for 5 |
| **Art Supplies** (Inka) | Festival | Balloon 5 |
| **Villager / Clay Store** | Chapter 2-1 | Ball of Clay 5, Pot 10 (5 uses) |
| **Pottery** (the Potter) | Town, after 2-2 | Ball of Clay, Pot |

**Mr. Tally pays:**

| Item | Coins | Item | Coins |
|---|---|---|---|
| Golden Koi | 40 | Health Potion | 6 |
| Rainbow Trout | 25 | Turnip | 5 |
| Swordfish | 20 | Seashell | 4 |
| Catfish | 15 | Cheese Wedge | 4 |
| Clay Carp | 12 | Ball of Clay | 3 |
| Pufferfish | 8 | Apple, Fresh Eggs, Dog Food, Balloon, Butter Pat | 2 |
| Shell Shield | 8 | Bait, Branch | 1 |
| Reed Pike | 7 | | |
| Sunfish, Sea Bass, Lopsided Teapot | 6 | | |
| Lake Perch, Sea Perch, Canal Minnow | 3 | | |

Key Items can't be sold, and **Sell all fish** sells every fish at once.

**Chef Crumb's Kitchen** cooks from recipe cards, which you keep once found.

| Dish | Ingredients | Effect | Recipe card |
|---|---|---|---|
| Health Potion (tonic) | Turnip + Butter Pat | Heals | By the Clay Corner café table |
| Cheese Wedge | 2 Butter Pats | +3 health | Library roof chest |
| Soup | 1 fish + 1 Turnip + 1 Pot use | +5 health | Chapter 2-1 nook chest |
| Breakfast Plate | 2 Fresh Eggs + 1 Turkey Bacon | +6 health | Chapter 2-2 crawl squeeze. *Turkey Bacon comes with farming, a later update.* |

**Madame Fizz's Alchemy** (Undertown) brews a Health Potion from **a fish + 1 Seashell**, or **a fish + 3 coins**.

**Trades:** Marina, 3 Seashells → Shell Shield. Waffles, Dog Food → 3 Fresh Eggs. 

---

## 13. Field guide: fish and creatures

**Fish.** Cast from a dock with Reel. When the bobber is yanked under, you have 2 seconds to press Space or Q. Bait makes bites faster and rare fish more common.

| Lake (town) | Rarity | Sea (Watercolor Coast) | Rarity | Canal (pottery village) | Rarity |
|---|---|---|---|---|---|
| Lake Perch | common | Sea Perch | common | Canal Minnow | common |
| Sunfish | uncommon | Sea Bass | uncommon | Reed Pike | uncommon |
| Catfish | rare | Pufferfish | uncommon | Clay Carp | uncommon |
| Golden Koi | very rare | Swordfish | rare | Rainbow Trout | very rare |

**Creatures.** The Journal has a page for each one: where it lives, how to beat it, and how many you've beaten.

| Creature | Where | How to beat it | XP |
|---|---|---|---|
| Smudge | Town, everywhere | Stomp | 1 |
| Prickles | Festival | Nib only (2 jabs) | 1 |
| Sidecrab | Coast | Stomp when its claws are down | 1 |
| Gull | Coast, canal | Hit it while it's low | 2 |
| Hermit Smudge | Lighthouse | Nib only: jab to flip, jab again (stomps just bounce) | 2 |
| The Blot | Lighthouse top | Jab tentacles, stomp head | 10 |
| Clay Creature | 2-1 | Stomp or jab | 2 |
| Teacup | 2-1, 2-2, 2-3 | Two hits | 1 |
| Teapot | Teapot Gang | 7 hits | 2 |
| Prickle (kiln) | 2-2 | 3 Nib hits; jump its fireballs | |
| Kiln Burrower | 2-3 boss | Pit trap, then strike its head or tail; at half health drop the roof slab to stun it | 12 |

---

## 14. Saving, health and XP

- **Save Blocks** (yellow blocks with a face) are the only way to save. Saving records your health but doesn't heal.
- When you open the game you get **Continue** or **New Game**. Continue returns you to your last Save Block with everything you had then.
- **Back up your save** with **Download save** under the game, and restore it anywhere with **Load save file**.
- **R** returns to the last checkpoint (falls also send you there). Checkpoints never save.
- **Running out of health:** "Sarah crumpled up!", then your last save loads.
- **XP and levels:**
  - Beating creatures earns XP. Lv 2 needs 15 XP, and each level after needs 10 more than the last.
  - Every level up gives **+5 max health** and a full heal.

---

## 15. Admin cheats

The cheat panel under the game is locked. Type **Test1** and press Unlock.

| Group | Jumps to |
|---|---|
| Level 0 | Part 2 start, the festival, after the chase, the results, the Smudge fight |
| Hub | Back in town after Level 1, the return-home scene, the general store with fish and bait, Level 1 replay |
| Level 1 | Every section: beach, tide flats, dock, shipwreck, fishing, hoops, far rock, drawbridge, lighthouse, Yellow Gem detour, top, boss, plus all gems and the Shell Shield |
| Chapter 2-1 | Landing, delivery road, canal, upper village, the gang, the Clay Store |
| Chapters 2-2 and 2-3 | 2-2 start, Scoop, studio, staff track, caves, gallery, the Master Kiln door; 2-3 start (clay mine), the Burrower |
| **After Level 2** (last in the Level 2 group, after the Burrower) | **Back in town after Level 2**: town with Scoop and the mug, ready to test the barn errand and the Potter |
| Tools | +20 coins, level up, fill the Journal, clear the save, restart |

`movement_test.html` is the original movement prototype, kept for reference.

---

## 16. Development notes

These record what changed in each playtest round, newest last.

### Art pass (2026-12-27)
The whole game now has softer, shaded paper art: wood grain floors and furniture, textured walls, layered soil and grass outside, detailed houses, stone and brick interiors, and a redrawn bedroom. Gameplay and where things stand are unchanged.

### Restored updates (Dec 27)

- **Take your painting.** At the easel in Sarah's bedroom, choose **Take it with me** to put **Sarah's Painting** in your Pockets. The Registrar enters it (and you can still enter a clay piece too). If you register without it, Sarah realises she left it at home.
- Fewer bottom-of-screen messages: only item gets, saves and locked or blocked hints. Losing health shows a shake, never text.
- Judging can't start until Prickles is dealt with. The balloon dog no longer leaves a second copy behind.
- Doors take one Space press.
- Trees drop exactly 2 apples on the first shake.
- The little flowers in the festival grass are gone (they flickered as the screen scrolled), and no other ground details flicker.
- The town is never grayed out after Level 1. Only the brief gray flash after judging remains, and the color comes fully back.
- No bottom-of-screen text when Sarah gets hurt; the shake shows it.
- Every seller uses the same pop-up shop window as Odds & Ends: Polly at Paws & Claws (Dog Food, Bait ×3), Inka (Balloons), the 2-1 villager and the Clay Store (Ball of Clay, Pot).

### Playtest round (Dec 27, afternoon)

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
- 2026-12-28 (later): this guide was rewritten as a player's guide; the Potter now pays 20 coins for seeing the degree (no Pot, so nothing competes with the Handmade Mug).

### Puzzles and Level 2 in three chapters (Dec 28)
- New Mario-style puzzles: the orchard rainbow blocks, the pet store speakeasy and its password, Nutty Nancy, the 2-1 wall-jump chimney, and the 2-2 prize wheel that fixes the cart.
- Level 2 is now three chapters with one villain, the Kiln Burrower: 2-1 sets it up (gray glaze, the bump in the road, the door swallowed), 2-2 ends when the mug opens the Master Kiln, and 2-3 is the mine, the new Kiln Flue climb and a rebuilt boss fight built around digging.
- No more random clay. The mug fires while you keep going.
- 2026-12-28 playtest round: digging is Scoop on Q, down into red clay only; only the equipped buddy acts; the Clay Mine has real floors and a rock wall on top; slippery glaze puddles; pendulum swing rings in the gallery; three gallery drop fights with a camera pan to the trampoline; paper tears on floors that give way; padlocks on locked doors and boss rooms; the Burrower can be hit on the head, gets angry at half health, and the slab stuns it; 2-3 no longer leads back into 2-2.
- The development-draft notice and badge for 2-2 are gone.
- 2026-12-28 late: phone and tablet touch controls (📱 button by the title); the Burrower coughs up the Folded Door, which unfolds on the arena floor as the way home (no unreachable door on the right); the Burrower arena floor is plain red clay and its pillars, slab and walls are gray stone; the "Back in town after Level 2" cheat moved to the end of the Level 2 cheats.
- 2026-12-28 night: Rainbow Stars replace the placed town objects. Each full level's boss drops a star (The Blot: red, the Kiln Burrower: orange), and every star has a matching podium in town that only that level's skill can reach. Placing one lights its stripe of a rainbow over the plaza. Also: the big teacups and teapots in the gallery drops use the 2-1 gang's jumps and steam, and the phone pad has no separate Jump button.
- 2026-12-28 evening playtest: Level 1 now ends with the gems in the lamp, then the Red Star comes down the beam, then home. Mrs. Maple's finale is five short lines. The clay errand and the Pottery Degree are gone: placing the Red Star (its podium is hinted by Mrs. Maple) opens the orange door, and the Potter's stall is a shop from the start. Finished doors keep their own color (no signs). The rainbow color blocks moved from the orchard to the bottom of the Clay Mine, where they bring the lift; the Burrower hunts you through the mine and can crack a stone for you. Burrower bumps cost 1 health everywhere. The talking turkey is gone (the barn just says locked). The chest and key in Part 1 are the designer's, not Grandma's. Dab reveals the festival pencil trail in either order. Calmer store fronts, a redrawn cat, whole boulders, and no how-to messages at the bottom of the screen.
