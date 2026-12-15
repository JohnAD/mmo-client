# Messages

Part of the [Hungry Battle Turtles example server](general.md).

This document lists the messages sent between the servers, and between the game client and the servers. Message names are working names. Packet layouts (protobuf) come later.

## Common Fields

Every message, in both directions, starts with a single unsigned 32-bit **header** field that packs two values:

| Bits | Mask | Value | Purpose |
| ---- | ---- | ----- | ------- |
| 0–15 | `0x0000FFFF` | Request ID (16-bit) | Matches a reply to the request that caused it |
| 16–23 | `0x00FF0000` | Packet type (8-bit) | Which message this is (for example, attempt to eat or copy in radius) |
| 24–31 | `0xFF000000` | Reserved | Always 0 for now |

- `header = (packet_type << 16) | request_id`
- The sender picks a request ID for each request, and the reply carries the same ID back.
- Request IDs wrap around to 0 after 65,535.
- In protobuf, the header is a `fixed32` field, so it always takes exactly 4 bytes. A plain `uint32` would also work, but since most headers are 65,536 or more it would take 3–4 bytes anyway.

> TODO: The packet type numbers, and what request ID a message carries when it isn't a reply to anything.

## Update Table

The world server records every change to the world (a pellet spawned or eaten, for example) as an update in an update table.

- Each update gets a quasi-random unsigned 32-bit ID. The table keeps updates in the order they happened; the ID only identifies an update and says nothing about its order.
- A requester asks for updates by sending the ID of the last update it saw. The world server replies with every update after that one in the table.
- The table has a fixed size. When it fills up, the oldest updates are deleted to make room.
- If a requester's last update seen has already been deleted, the world server can't tell what it missed. The requester has to get a fresh copy instead: copy parts for the play server, or a copy in radius for a client.

> TODO: Table size, and the message the world server sends when the last update seen is no longer in the table.

## Play Server ↔ World Server

### Permissions

Server-to-server messages have different permissions from client messages. The world server accepts the copy part request below only from the play server. Clients can never request a full copy, only a copy in their view radius (see [Game Client ↔ World Server](#game-client--world-server)).

> TODO: How the world server tells a server connection from a client connection.

### Startup

When the play server starts a new game, it needs a full copy of everything: the grid and all pellets. Packets are limited to 1200 bytes, so it gets the copy one part at a time, sending many copy part requests until it has the whole world. It builds its [view of the land](play-server.md#view-of-the-land) from those parts.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Copy part request | Play → World | Ask for a full copy of one part of the world (server only) |
| Copy part | World → Play | The grid and pellets in that part |

> TODO: How the world is divided into parts, and how big a part is.

### Polling for Updates

After startup, the play server only polls for changes. Each poll includes the ID of the **last update seen**, and the world server replies with every update after it (see [Update Table](#update-table)).

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Updates request | Play → World | Ask for updates after the last update seen |
| Updates | World → Play | Those updates, each with its ID |

> TODO: The poll interval.

### Eating Pellets

See [Eating Pellets](world-server.md#eating-pellets).

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Attempt to eat | Play → World | A turtle touched a pellet and wants to eat it |
| Ate it | World → Play | The turtle was first; the pellet is removed and the turtle gets its FP |
| You missed it | World → Play | Another turtle got the pellet first |

## Game Client ↔ World Server

The game client uses both kinds of request, limited to the area around the player's turtle:

- **Updates in radius:** the usual request, sent often. Returns updates within the view radius after the client's last update seen.
- **Copy in radius:** sent occasionally (about once per second) to get a fresh full copy of everything within the view radius. This corrects anything the client missed or got wrong.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Updates in radius request | Client → World | Ask for updates near the turtle after the last update seen |
| Updates in radius | World → Client | Those updates, each with its ID |
| Copy in radius request | Client → World | Ask for a full copy of everything near the turtle |
| Copy in radius | World → Client | Everything within the view radius |

The view radius (how far a turtle can see) is a fixed number that hasn't been decided yet.

> TODO: View radius, how often updates in radius are sent, and whether the copy in radius interval of about 1 second holds up.
