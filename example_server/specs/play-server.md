# Play Server

Part of the [Hungry Battle Turtles example server](general.md).

The play server is the source of truth for players and everything else that moves.

## Responsibilities

- Tracking every turtle: human, NPC, and disconnected.
- Tracking bullets. Bullets are tracked the same way as turtles.
- Adding NPC turtles when a game has fewer than 40 human players, and driving them by algorithm (see [gameplay](gameplay.md#joining-dying-and-respawning)).
- Playing a disconnected player's turtle as an NPC until the player reconnects.
- Sending the world server every player's turtle position each frame, so it knows what is within each client's view radius (see [Player Positions](messages.md#player-positions)).

## View of the Land

The [world server](world-server.md) owns the grid and the food pellets. To move turtles and bullets, keep them out of the moat, and detect when a turtle touches a pellet, the play server keeps its own copy of the land: the grid and the pellets. The world server keeps this copy up to date, and the world server's version is always the authority.

The play server's copy is only for detecting contact. When a turtle touches a pellet, the play server sends an attempt to eat and adds the pellet's FP (and LP) only when the world server confirms. If the world server replies "you missed it", the turtle gets nothing. See [Eating Pellets](world-server.md#eating-pellets).

### Staying in Sync

- When the play server starts a new game, it gets a full copy of the world from the world server, one part at a time because packets are limited to 1200 bytes.
- After that, it polls the world server for changes since the last update it saw.
- This small game runs only one play server, so the Python code keeps the copy in a local singleton: one in-process object that records what is where.

See [Messages](messages.md#play-server--world-server) for the messages involved.

## Players as Seen by the World Server

The [world server](world-server.md) only knows about players. NPC turtles and bullets look like any other player to it; a bullet is just a tiny player.

> TODO: Tick loop, collision handling, and the messages exchanged with the client and the world server.
