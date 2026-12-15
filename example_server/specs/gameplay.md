# Hungry Battle Turtles: Gameplay

Gameplay, world layout, and match rules for the example game. Server architecture, assets, and deployment are in [general.md](general.md).

Units follow the [client spec](../../specs/general.md): a block is 16 × 16 world units, and Z height is measured in world units.

## Gameplay

> TODO: Describe the game's premise.

### Winning

A turtle wins by living long enough to die of old age. When its FP reaches the level 9 threshold (1,280 FP), it dies of old age instead of growing (see [Growth](#growth)). Any other death, such as being killed in a fight or exiting the game, is not a win.

A turtle that dies of old age drops a gold pellet, like any other turtle of level 6 or higher. Each old-age win counts toward the player's score for the [grand winner](#grand-winner) at the end of the game.

> TODO: Whether the player respawns on the launch ring after an old-age win.

### Joining, Dying, and Respawning

- A game holds up to 400 players. When a game starts, players are dropped in as new turtles on the launch ring.
- New players can join a game in progress as long as it has fewer than 400 active players.
- If a game has fewer than 40 human players, the play server adds NPC turtles to bring the total up to 40.
  - The play server also drives NPC turtles by algorithm.
  - The world server has no concept of an NPC. To it, an NPC is just another player.
- A turtle can stay on the launch ring as long as its player likes, but it makes no progress there. NPC turtles launch almost immediately.
- When a turtle dies:
  - A human player gets a new turtle on the launch ring.
  - An NPC comes back only if the game has 300 players (3/4 of the maximum) or fewer. Above that, it is removed to make room for new human players.
- If a player exits the game, their turtle dies immediately.
- If a player loses their network connection, the play server plays their turtle as an NPC until the connection returns, and then the player resumes control. If the turtle dies while the player is still disconnected, it follows the NPC rule above and may be removed.

### Movement

- **W / S:** move the turtle forward / backward.
- **A / D:** rotate the turtle left / right.
- **Mouse left/right:** turns the camera view.
- **Mouse wheel:** zooms the view in / out.

Forward/backward speed depends on the turtle's size (see [Growth](#growth)). Rotation speed never changes: turtles of every size always turn quickly.

### Food

In the arena, a turtle eats a food pellet by touching it, and the pellet disappears. If several turtles touch the same pellet at once, only the first one gets it. Pellets are worth feed points (FP):

| Pellet | FP | Source |
| ------ | -- | ------ |
| Blue | 1 | Random spawn, or dropped by a dead turtle of level 0–3 |
| Red | 5 | Random spawn, or dropped by a dead turtle of level 4–5 |
| Gold | 40 | Dropped by a dead turtle of level 6 or higher |

- Whenever the arena has fewer than 1000 blue and red pellets in total, new ones spawn at random locations.
- A dying turtle drops one pellet at its center, chosen by its [level](#growth) as shown in the table.

The arena is 492 × 492 blocks (the world minus the launch ring and moat on each side), so 1000 pellets is about one pellet per 240 blocks.

#### Growth

A turtle grows one size level each time its total FP reaches the next threshold. The thresholds start at 5 FP and double each level. Each level multiplies the turtle's diameter by about √2, which doubles its area, so a turtle's area roughly doubles each time its FP doubles. Diameters are integers: 15 × √2^level, rounded down. Growth stops at level 8, with a maximum diameter of 240 world units (15 blocks).

Bigger turtles are slower. A level 0 turtle moves at 24 world units per second, and speed halves every two levels: 24 × (1/√2)^level, rounded down, with a minimum of 2.

Bullet diameter is half the turtle's diameter, rounded down, up to a maximum of 60 world units. Bullet LP is a quarter of the bullet's diameter, rounded to the nearest integer (halves round up). See [Fighting](#fighting).

| Level | FP needed | Diameter (world units) | Speed (world units/sec) | Bullet diameter (world units) | Bullet LP | Shot delay (sec) |
| ----- | --------- | ---------------------- | ----------------------- | ----------------------------- | --------- | ---------------- |
| 0 | 0 | 15 | 24 | 7 | 2 | 1 |
| 1 | 5 | 21 | 16 | 10 | 3 | 1 |
| 2 | 10 | 30 | 12 | 15 | 4 | 1 |
| 3 | 20 | 42 | 8 | 21 | 5 | 1 |
| 4 | 40 | 60 | 6 | 30 | 8 | 1 |
| 5 | 80 | 84 | 4 | 42 | 11 | 1 |
| 6 | 160 | 120 | 3 | 60 | 15 | 1 |
| 7 | 320 | 169 | 2 | 60 | 15 | 1 |
| 8 | 640 | 240 (max) | 2 | 60 | 15 | 1 |
| 9 | 1280 | Dies of old age ([win](#winning)) | — | — | — | — |

### Fighting

Turtles fight by spitting bullets. A bullet's diameter is half the spitting turtle's diameter, rounded down, up to a maximum of 60 world units. See the [Growth](#growth) table for the size at each level.

- Shooting is free: it costs no LP or FP.
- A turtle must wait 1 second between shots.
- A bullet lasts 5 seconds, so its range is the distance it travels in 5 seconds. It disappears when its time runs out, when it leaves the map, or when it runs out of LP, whichever comes first.

#### Life Points (LP)

Both turtles and bullets have life points (LP).

- A turtle starts with 4 LP and gains 1 LP for every FP it eats.
- A bullet's LP depends on its diameter (see the [Growth](#growth) table).
- When a bullet hits a turtle, both lose the same amount of LP: the smaller of their two LP values. Whichever reaches 0 disappears (the bullet) or dies (the turtle). If they have equal LP, both are destroyed.
- A bullet can hit each turtle only once. If it survives a hit, it keeps flying and can hit other turtles with its remaining LP.
- Losing LP never shrinks a bullet or a turtle; both keep their size.
- Hits never reduce a turtle's FP. A turtle that survives a hit keeps its FP, level, and size, and keeps gaining FP as it eats.

**Balance note:** A big turtle can have a lot of LP, but it is very slow and an easy target. Its LP total also assumes it kept its LP while growing, and that is hard to do in a busy game.

> TODO: Other fighting rules: how to spit, bullet speed, whether a bullet can hit the turtle that spat it, and whether bullets can hit turtles on the launch ring.

### Players

Players are circular turtles with clearly visible heads and feet. A turtle starts at 15 world units in diameter (just under one block) and can grow to 240 world units (15 blocks).

Each turtle tracks:

- **FP (feed points):** total food eaten. FP sets the turtle's level and size, and it never decreases.
- **LP (life points):** starts at 4 and goes up by 1 per FP eaten. Bullet hits reduce it, and the turtle dies at 0.
- **Level:** set by FP (see [Growth](#growth)). It sets the turtle's diameter, speed, and bullet size.

## World

The world is 512 × 512 blocks (8192 × 8192 world units). From the outside edge inward, it has three zones:

1. **Launch ring:** a ring of land 4 blocks deep, at a height of 64 Z (4 blocks).
2. **Moat:** a ring of blue water 6 blocks across, at a height of 0 Z.
3. **Arena:** all the remaining land in the center.

### Launch Ring

- The launch ring is a safe zone. Turtles can walk through each other there, and they cannot fight or feed.
- When a turtle presses against the inner edge of the ring, a pop-up lets the player choose a landing spot. The spot must be within 20 blocks of the turtle and inside the arena.
- The turtle is then launched over the moat to that spot.

### Moat

- Turtles cannot enter the water or swim.
- The only way to reach the arena is to be launched from the launch ring over the moat.

### Arena

- Turtles feed, move, fight, and ultimately die in the arena.
- Turtles cannot pass through each other here. When two turtles collide, the larger one pushes the smaller one. If they are the same size, the turtle with the lower player ID pushes.
- Each arena block is plain dirt in one of four shades of light brown. Block heights are above 64 Z and rise and fall gradually.
- Each game instance generates the dirt shades and height pattern with a pseudo-random algorithm. Height and shade are purely cosmetic and don't affect gameplay.
- Each arena block is either empty or holds one food pellet. A pellet is a blue, red, or gold circle, 8 world units in diameter, drawn on the block's dirt texture.

## Matches

A game ends after 15 minutes by default. The length is set in `config.toml` (see [Configuration](general.md#configuration)).

### Grand Winner

When the game ends, one player is named the grand winner:

1. The player with the most [old-age wins](#winning) is the grand winner.
2. If players are tied on old-age wins, or nobody won by old age, the player whose turtle reached the highest FP at any point in the game wins. Since FP resets when a turtle dies, this is the FP of that player's best turtle.

### Player Names

Player names are kept only until the game server stops or restarts. The example doesn't store lasting accounts or account names; server variants can add that if they want.
