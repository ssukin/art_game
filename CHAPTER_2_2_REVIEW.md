# Chapter 2-2 playtest review

The target is an original paper platforming chapter with readable silhouettes, characterful buddies, deliberate route choices, and mechanics tied to the pottery setting. This remains a development draft for Sarah's feedback.

## Problems corrected

- **Burrower readability and attack access.** The old separate humps, head, tail and floating limbs did not read clearly as one enemy. Its stationary tail opening lasted under two seconds, and entering did not equip the required tool. The revised creature has a teal body of overlapping folded-paper scales, matching blue ceramic head and digging claws, a connected yellow spade-shaped tail, a four-second recovery opening, clear damage feedback and numbered health. Entry equips Scoop. Q attacks the soft tail; the head and claws stay armored. The camera follows the relevant action while keeping Sarah visible. Raised back rails now trail the correct side in both travel directions.
- **Proof-of-pottery bypass.** The junction's maintenance tunnel could skip the required mug. It now observes the same finished-mug requirement as the studio's next door and service passage. Returning through the entrance remains possible.
- **Wrong-route recovery.** Boarding near a track's far end could immediately drive back into the same cave exit. Boarding there now initially travels in reverse. A/Left and D/Right remain available to change direction. Repeatable return tunnels provide another way to retry a fork from its start.
- **Cart identity and feedback.** The opening cart stays in the world and can be boarded by jumping or Space. Q handles moving track switches, taught once. A cart crushes pottery enemies for normal rewards and blocks low fireballs. Cave mouths continue its route; a safe stopping area precedes regular doors and clay walls.
- **Discovery and access rules.** Scoop is found in the old toolbox at the end of the abandoned spur, appears in the Buddy pocket and equips with E. Staff entry requires personal clay, obtainable from the store or a repeatable pile by the entrance. Each dig has a 20% usable-clay chance. The waiting room no longer connects directly to Staff. The clerk is raised and offset behind the table so Sarah and her interaction indicator do not cover his face.
- **Pottery flow.** There is one round pottery wheel, without a board-shape menu. A finished, fired mug proves that Sarah is a potter. Firing can finish while remaining in the studio; it does not require a hidden room-visit condition.
- **Gallery consistency.** No Dab puzzle remains. A visible valve uses Space, three overhead hooks use Reel, and the final chain stops the second feed. Each fragile floor has its own three-cup pit and victory trampoline returning to that crossing's left bank. The gallery title and generic Back/Onward door labels are removed.
- **Visual signals.** Space interactions show a !. Hidden discoveries use a small sparkle instead of a full outline; faded objects regain color. The freight sign and its gate are removed. Dialogue does not make Sarah blink, and Monty's scenes clear screen flash/shake and hold scene animation steady.

- **Scoop animation.** Removed the separate shovel icon that appeared in front of Sarah during an attack. Scoop now appears once, swinging from her hand and returning to his following position. The boss has an angular teal-and-blue design and yellow spade-shaped weak point, with no brown tubular silhouette or pink spiral.

## Verification

- Completed a Burrower victory with normal movement and the real Q key handler, starting at ten health. The run did not change the boss's health, phase or position, refill player health, or grant temporary invulnerability during combat. It visited burrowing, warning, biting, recovery and raised-back phases, then opened the victory exit.
- Separately checked landing and horizontal carrying on the back rails in both directions.
- Checked cart boarding/reversing, enemy rewards, fireball blocking, moving fork selection, cave continuation, safe door stops, the additional staff track, and repeated return-tunnel trips.
- Checked all three distinct pit fights, their victory trampolines, left-bank returns and Reel crossings.
- Checked Scoop discovery/equipment, clay failure and success around the 20% boundary, the clay entry gate, the complete mug workflow, and the maintenance proof gate.
- Checked current-health saving, fresh-page loading, and migration of older Shovel items into Scoop ownership.
- Re-ran the existing clay-store exit, recipe permanence and pottery combat checks. No browser errors were reported by these checks.

## Remaining playtest judgments

These checks establish that the revised routes and fight function. Human feedback is still needed on walking time, how quickly the fork choices read, three consecutive pit fights, and the 25-second firing wait. They do not establish final pacing or visual polish across every room. The development notice remains visible, and this playable snapshot is published from the repository main branch.

## Directional mine follow-up

Added a complete cave-route mine between the diggings and gallery: player-carved tunnels, four-direction digging, bedrock, two buried supply pockets, roaming cups and a far-side lift. Scoop now thrusts down into ground and fossils, sideways into walls, and in the selected direction underground. His Burrower strike is retained. The continuous hold-direction+Q control was checked separately from single-cell digs. A browser traversal reached both pockets and the lift, saved and loaded cleared terrain without healing, and verified bedrock, cup combat and recovery to the surface. The boss playthrough and clay/mug progression checks still pass.
