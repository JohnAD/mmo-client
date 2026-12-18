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
- A message that isn't a reply to anything, such as self state, uses request ID 0.
- Requests never use 0, so request IDs wrap around to 1 after 65,535.
- In protobuf, the header is a `fixed32` field, so it always takes exactly 4 bytes. A plain `uint32` would also work, but since most headers are 65,536 or more it would take 3–4 bytes anyway.

### Packet Types

This is the single global list of packet type numbers. Every message type has exactly one number, and no number is used twice. Add new messages to the end of the table with the next free number.

| Type | Message | Direction |
| ---- | ------- | --------- |
| 0 | (reserved, never sent) | — |
| 1 | Copy part request | Play → World |
| 2 | Copy part | World → Play |
| 3 | Updates request | Play → World |
| 4 | Updates | World → Play |
| 5 | Attempt to eat | Play → World |
| 6 | Ate it | World → Play |
| 7 | You missed it | World → Play |
| 8 | Hello | Client → Play or World |
| 9 | Updates in radius | World → Client |
| 10 | Copy in radius request | Client → World |
| 11 | Copy in radius | World → Client |
| 12 | Controls | Client → Play |
| 13 | Self state | Play → Client |
| 14 | UI state | Client → Play |
| 15 | Launch self | Client → Play |
| 16 | Game settings request | Client → Game |
| 17 | Game settings | Game → Client |
| 18 | Other players | Play → Client |
| 19 | Player positions | Play → World |

Numbers 20–255 are free.

## Update Table

The world server records every change to the world (a pellet spawned or eaten, for example) as an update in an update table.

- Each update gets a quasi-random unsigned 32-bit ID. The table keeps updates in the order they happened; the ID only identifies an update and says nothing about its order.
- The play server asks for updates by sending the ID of the last update it saw. The world server replies with every update after that one in the table.
- Clients don't ask. The world server pushes updates to each client every frame and remembers the last update it sent to that client.
- The table has a fixed size. When it fills up, the oldest updates are deleted to make room.
- If the play server's last update seen has already been deleted, the world server can't tell what it missed, and the play server has to get a fresh copy using copy parts. Clients are repaired by their regular copy in radius.

> TODO: Table size, and the message the world server sends when the last update seen is no longer in the table.

## Play Server ↔ World Server

### Permissions

Server-to-server messages have different permissions from client messages. The world server accepts the copy part request below only from the play server. Clients can never request a full copy, only a copy in their view radius (see [Game Client ↔ World Server](#game-client--world-server)).

The world server never accepts a position from a client. Where each player's turtle is always comes from the play server (see [Player Positions](#player-positions)).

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

### Player Positions

To work out what is within each client's view radius, the world server needs to know where each player's turtle is. The play server is the source of truth for positions, so it sends them to the world server every frame.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Player positions | Play → World | Sent every frame: the current position of each connected player's turtle |

Positions for up to 400 players won't fit in one 1200-byte packet, so the play server splits them across several packets.

> TODO: Exactly which players are included (connected human players only, or every turtle and bullet), and the per-player layout.

> MUCH LATER TODO: Once the design is done, check whether the world server really needs player positions. It may turn out not to, and this message could be dropped.

### Eating Pellets

See [Eating Pellets](world-server.md#eating-pellets).

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Attempt to eat | Play → World | A turtle touched a pellet and wants to eat it |
| Ate it | World → Play | The turtle was first; the pellet is removed and the turtle gets its FP |
| You missed it | World → Play | Another turtle got the pellet first |

## Game Client ↔ World Server

The world server pushes world changes to each connected client. The area sent is always centered on the player's turtle, using the position from the play server (see [Player Positions](#player-positions)), never a position from the client.

- **Updates in radius:** sent by the world server every frame, without being asked. It holds the updates within the view radius since the last updates in radius sent to that client.
- **Copy in radius:** the client asks for one about once per second to get a fresh full copy of everything within the view radius. This repairs anything lost to dropped packets. The request carries no position.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Updates in radius | World → Client | Sent every frame: world changes within the view radius, each with its ID |
| Copy in radius request | Client → World | Ask for a full copy of everything near the turtle |
| Copy in radius | World → Client | Everything within the view radius |

The view radius (how far a turtle can see) is a fixed number that hasn't been decided yet.

The play server and the world server don't share frame timing. Each runs on its own clock, and the two stay roughly in step only because their system clocks run at about the same rate. The client gets one frame update from each server per frame, but they won't arrive in lockstep.

> TODO: View radius, and whether the copy in radius interval of about 1 second holds up.

## Game Client ↔ Play Server

### Controls

- When the player presses or releases a control, the client sends a **controls** message to the play server. The play server sends nothing back.
- A controls message always carries the full set of controls currently held, for example "W and A". Releasing everything sends a controls message with nothing held. The controls are:
  - **W, A, S, D:** movement (see [Movement](gameplay.md#movement))
  - **Fire:** set while Space is held, or while the left mouse button is held in UI state 0
- If the play server gets no controls message for 16 frames (half a second), it assumes every control has been released and the turtle stops. This covers lost packets and dropped connections.
- So that a held control isn't treated as released, the client repeats its controls message while anything is held, at least every 8 frames (half the timeout).
- Firing doesn't create a bullet on the client. The player sees a new bullet only after the play server creates it and sends it in a frame update.

### Frame Updates

Every frame, the play server sends the client two messages:

- **Self state** describes the player's turtle. The client uses it to show where its turtle really is and to update the HUD. Self state carries:
  - position (X and Y in world units)
  - facing direction (0–63; see [Directions](../../specs/general.md#directions))
  - FP
  - LP
  - level
  - UI state (see [UI State](#ui-state))
- **Other players** carries the changes since the last frame for every other player within the view radius. Bullets are included, since a bullet is a kind of tiny player.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Controls | Client → Play | The controls currently held (possibly none) |
| Self state | Play → Client | Sent every frame: the turtle's position, direction, FP, LP, level, and UI state |
| Other players | Play → Client | Sent every frame: changes to other players and bullets within the view radius |

More fields may be added to self state later.

> TODO: What other players carries for each player and bullet, and how the client gets a full picture when it first joins or misses frames.

### UI State

Self state includes a **UI state** integer that tells the client when the server expects the player to interact with a pop-up. 0 means no pop-up; other values each name a pop-up.

| UI state | Meaning |
| -------- | ------- |
| 0 | Normal play, no pop-up |
| 1 | Launch pop-up: the player is choosing a landing spot (see [Launch Ring](gameplay.md#launch-ring)) |

#### Launch Pop-up

1. When the turtle reaches the inner edge of the launch ring, the play server sets the UI state to 1 (launch pop-up), and the turtle stops moving.
2. The client shows that a new UI state is expected. Exactly how is not defined yet.
3. The player then does one of two things:
   - **Cancels** with Escape or by clicking the pop-up's X. The client sends a **UI state** message cancelling the pop-up.
   - **Clicks a landing spot.** The client sends a **launch self** message with the spot's X and Y in world units.
4. The pop-up ends when the play server sets the UI state back to 0, either because the launch was cancelled or because the launch started.
5. After a cancel, the play server moves the turtle one world unit back from the inner edge, away from the moat. The client sees the new position in the next self state.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| UI state | Client → Play | Respond to the current pop-up, for example to cancel the launch pop-up |
| Launch self | Client → Play | Launch the turtle to this X, Y |

Self state arrives every frame, so the client can tell whether its message got through. If the UI state hasn't changed after a few frames, it can send the message again.

> TODO: What the play server does with a launch self to a spot that isn't allowed.

## Keeping Connections Alive

The play server and the world server push frame updates to each client without being asked, so they need to know when a client has gone away.

- If the client has sent nothing to the play server or the world server in the last second, it sends that server a **hello**.
- Any message from the client counts, not just hello. Active players already send controls to the play server regularly, and every client sends copy in radius requests to the world server about once per second, so hello mostly covers idle players.
- If a server hears nothing from a client for 3 seconds, it stops sending frame updates to that client. This allows for one or two lost hellos.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Hello | Client → Play or World | "I'm still here": sent after 1 second of silence |

## Game Client ↔ Game Server

### Game Settings

The client doesn't read `config.toml`. Instead, it asks the game server for the settings it needs, so the server stays the single source of truth and operators can change values without shipping a new client.

Only the values the client needs are sent, such as world size, TimeSlices per second, view radius, game length, and the parts of the growth table the client uses to draw turtles and bullets. Server-only values, such as the NPC fill target or the update table size, stay on the server.

| Message | Direction | Purpose |
| ------- | --------- | ------- |
| Game settings request | Client → Game | Ask for the game's settings |
| Game settings | Game → Client | The config values the client needs |

> TODO: The exact list of values sent, and when the client asks (for example, right after login).
