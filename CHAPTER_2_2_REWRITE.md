# Chapter 2-2: review and rewrite pitch

*Written 2026-12-28 for Sarah. **Decided 2026-12-28:** Direction A, spread across Chapters 2-1, 2-2 and a new 2-3, with the Burrower swallowing the door at the end of 2-1. It is built; see GAME_GUIDE.md section 6 for the final structure. The rest of this file is the original pitch, kept for reference. The older `CHAPTER_2_2_REVIEW.md` is the previous assistant's bug-fix log. This file is the design review.*

---

## 1. The short version

2-2 has strong pieces: the cart, the track forks, making your own mug, the directional mine, and a real boss. It plays like a **systems prototype**, though, not a chapter. There are too many one-time rules, there's random failure, the goal isn't clear, and the boss barely uses the buddy you just got.

The fix is to give the chapter **one goal, three acts and one star mechanic (Scoop)**. Every room should reuse something Sarah already knows, and the boss should be the final exam for Scoop.

**Recommendation: Direction A**, "The Kiln Works". It keeps Scoop and the mug and rebuilds the boss around digging. Directions B and C are there if you'd rather swap the buddy or the enemy.

---

## 2. What works (keep)

- **The cart and track forks.** Choosing a route by flipping a switch with Reel is a great "you already know this" moment (Reel pulled the drawbridge and ferry).
- **Making the Handmade Mug.** It's personal, it's the orange door's town object, and it proves Sarah is a potter. That's a strong story beat.
- **The directional mine.** Carving your own path is the clearest "new skill" moment in the chapter.
- **A boss with a weak spot.** The Burrower already has a readable tail.

## 3. What's holding it back

| Problem | Where | Why it hurts |
|---|---|---|
| **No clear goal at the start** | Working Kilns | The player doesn't learn why they're here (fix the kilns? find the door? make a mug?) until rooms later. |
| **Random failure** | 20% clay chance at the pile, walls and seams | Digging and getting "wrong blend" 4 times out of 5 feels like a bug, not a puzzle. |
| **Too many single-use rules** | Return tunnels, staff/visitor doors, the 25-second firing timer, valves, pit trampolines | Each one gets explained once and never builds on anything. That breaks your mechanics rule. |
| **Old mechanics dropped** | Dab is gone from the gallery; no tipping shelves, cracked planks, rolling balls or crawl (until the new squeeze) | 2-2 feels like a different game than 2-1. |
| **The boss doesn't test Scoop** | Kiln Burrower | You only press Q on a tail. Nothing about the fight needs *digging*. |
| **Length without growth** | Over 10 rooms | Lots of walking between ideas. A AAA chapter would be shorter and denser. |
| **Story loose ends** | Folded door, clerk, gray glaze, Burrower | Four threads, and none of them pays off in the boss. |

## 4. The mechanics ledger (the rule going forward)

Every chapter **reuses at least four mechanics** Sarah already knows, **introduces one star mechanic** (the new buddy) safely, **twists it twice**, and the **boss is mostly the star mechanic**, plus one or two older ones. This rule is now in `GAME_GUIDE.md` section 7b.

What 2-2 should reuse, and where:

| Known mechanic | Where it comes back in 2-2 |
|---|---|
| Reel: pull a mover | Right the tipped cart; flip track switches |
| Reel: swing ring | Glaze gallery hooks; boss phase 2 |
| Dab reveal | Shows clay seams (where good clay is), so no more random 20% |
| Tipping shelves and cracked planks | Kiln drying racks in the Delivery Hall |
| Rolling clay balls | Runaway carts and pots rolling down the freight line |
| Crawl (Down) | Diggings squeeze (built), and boss phase 2 squeezes the Burrower can't fit |
| Nib jab and stomp | Teacups, Prickles, and the stuck Burrower |
| **Star: Scoop digs** | Clay pile, walls, the mine, and the **whole boss** |

---

## 5. Three directions

### Direction A (recommended): "The Kiln Works", Scoop stays

**Logline:** *The kilns are coughing gray glaze over the pottery town. To get into the Master Kiln and stop it, Sarah has to prove she's a real potter, then dig out the thing that's been chewing through the glaze lines.*

**Act 1, Freight (Reel review, about 10 minutes)**
1. **Working Kilns.** A Save Block. The Potter says the goal in two lines: the glaze is leaking, and only potters get into the Master Kiln. Reel rights the tipped cart.
2. **Freight Tunnels.** Track forks with Reel. Pots roll down the line toward Sarah: jump them or ride the cart through (rolling balls are back).
3. **Abandoned Spur.** Find **Scoop**: dig a soft pile under a cracked plank. The intro is safe because the floor gives way onto a soft landing.

**Act 2, Studio (Scoop is taught, twice twisted, about 15 minutes)**

4. **Diggings.**
   - Dab reveals clay seams, and Scoop digs the seam. It works every time, with no random chance.
   - Soft walls block the way.
   - The crawl squeeze with the Breakfast Plate Recipe is already built.
5. **Studio.**
   - Make the mug on the wheel.
   - Put it in the kiln. It fires *while* you do the next room, so there's no timer to wait on.
6. **Clay Mine (twist 1).** Dig your own route down. Teacups chase you through the tunnels you've opened.
7. **Glaze Gallery (twist 2).** Dig under the glaze channels to drain them, and swing on Reel's hooks over the rest. Dab turns the drained tiles back into pictures.
8. Collect the fired mug. It's the key to the Master Kiln door.

**Act 3, The Master Kiln (boss, about 6 minutes)**

9. **Burrower's Approach.**
   - Kiln drying racks: tipping shelves plus cracked planks.
   - A Save Block before the door.
10. **The Kiln Burrower, remastered.** See below.
11. The way home: the folded door is in its nest. The Pottery Degree pays off with the Potter in town.

**Boss: The Kiln Burrower (Scoop's final exam)**
- **Phase 1, Pitfall.**
  - The Burrower circles under a soft clay floor, and a moving bump shows where it is.
  - Sarah digs pits ahead of it with Scoop.
  - When it surfaces into a pit, it's stuck, and its tail pops up. Jab it with Nib or stomp it.
  - It takes 3 hits.
- **Phase 2, Collapse.**
  - It smashes into the wall, and the arena becomes a small cutaway mine.
  - Sarah tunnels with Scoop while it chases through the clay behind her.
  - Crawl squeezes are too narrow for it.
  - A Reel ring swings her over a glaze pool.
  - The phase ends when she digs out the support under a loose boulder and drops it on the Burrower.
- **Phase 3, Kiln Roof.**
  - It climbs the kiln walls and spits fireballs. The cart blocks fireballs, as it already does.
  - Sarah digs out the three soft clay pillars holding up the roof brick while riding the cart around the arena.
  - The roof brick falls, the Burrower coughs up the **Pottery Degree**, and the gray glaze stops.
- Every phase is mostly Scoop, with Nib, Reel, the cart and crawling in support.

**Cut or fold in:**
- Return tunnels: cut. Reversing the cart is enough.
- The visitor/staff split: fold into one Potter conversation.
- The pit trampolines: cut, since digging drains the pits now.
- The 20% clay chance: replaced by Dab seams.
- The 25-second timer: replaced by firing during the mine.

**Why A:** it keeps the mug (the orange door's object) and Scoop. Digging also leads straight into **farming**, since Scoop can till the barn's field later. And it fixes the boss with the least new art.

### Direction B: swap the buddy, "Puff the bellows"

- **New buddy: Puff, the kiln bellows.** Q blows air.
- **What air does:**
  - pushes carts and rolling pots;
  - cools glowing kiln bricks into platforms;
  - blows fireballs back;
  - lifts Sarah on hot updrafts.
- **Boss: the Kiln Burrower, overheated.** Its back glows. Puff cools a patch to make it brittle, and Nib cracks it.
- **Pros:** air is fresh and very "kiln". The fights are flashier.
- **Cons:**
  - Scoop, the fossil dig, the dino bone and the farming tie-in all need a new home.
  - It costs more art and code.
  - The mine would have to go.

### Direction C: keep Scoop, swap the enemy, "The Gray Glaze Golem"

- **New boss: a giant pot golem**, made of gray-glazed pieces from every broken pot in 2-1. This pays off the teapot gang's "revenge for broken pots" story.
- **The fight:**
  - Sarah digs trenches it stumbles into.
  - She digs out the floor so pieces fall off it.
  - Reel pulls off its glaze plates.
- **Pros:** the strongest story link to 2-1.
- **Cons:**
  - It's a new boss from scratch.
  - The Burrower and its mine theme are lost.
  - Digging is less central than in A.

---

## 6. Small fixes worth doing in any direction

- State the chapter goal in the first room, in two lines max (plot, not instructions).
- Put a Save Block before every boss and before every long section (2-1 now has one at the canal).
- Drop the "2-2 DEVELOPMENT DRAFT" badge once you sign off.
- Keep picture hints, not sentences (cart and mine are done).
- Every room title fades after about 2.5 s (done).

## 7. Questions for Sarah

1. Which direction: A, B or C? (I recommend A.)
2. Should the folded door stay as the way home, or should the Burrower have swallowed it (more payoff in the boss)?
3. Is a shorter chapter (about 30 minutes) better than the current length?
