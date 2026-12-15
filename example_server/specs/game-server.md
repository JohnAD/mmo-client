# Game Server

Part of the [Hungry Battle Turtles example server](general.md).

The game server is the client's first point of contact.

## Responsibilities

- Player login and logout.
- Queueing players for games.
- Giving the client the addresses of the [play server](play-server.md), [world server](world-server.md), and [asset server](asset-server.md).

The example has no lasting accounts. Player names are kept only until the game server stops or restarts (see [Player Names](gameplay.md#player-names)).

> TODO: Login flow, queueing rules, and the messages exchanged with the client.
