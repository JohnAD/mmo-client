# World Server

Part of the [Hungry Battle Turtles example server](general.md).

The world server is the source of truth for the square grid.

## Responsibilities

- Holding the grid (see [World](gameplay.md#world) for the layout).
- Holding the food pellets: which arena blocks have one and what color it is. The world server spawns new pellets, removes eaten ones, and adds the pellets dropped by dying turtles (see [Food](gameplay.md#food)).
- Pushing world changes within each client's view radius to that client every frame (see [Game Client ↔ World Server](messages.md#game-client--world-server)). Player positions come from the play server; the world server never accepts a position from a client.
- Answering polls from the [play server](play-server.md) with the latest grid and pellet updates, so its view of the land stays current (see [Staying in Sync](play-server.md#staying-in-sync)).

## Eating Pellets

The world server is the source of truth for the world, so a pellet is eaten only when the world server says so.

1. When a turtle touches a pellet, the play server sends the world server an **attempt to eat** message for that turtle.
2. The world server honors only the first attempt it receives for a pellet. It removes the pellet and confirms to that turtle that it ate it.
3. Every later attempt on the same pellet gets a **you missed it** reply.

This also settles races: when several turtles try to eat the same pellet, the first to ask gets it.

## Players

The world server has no concept of NPCs or bullets. Everything the [play server](play-server.md) tracks looks like a player to it: an NPC turtle is just another player, and a bullet is just a tiny player.

> TODO: Grid generation, and the messages exchanged with the client and the play server.
