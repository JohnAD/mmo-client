# Hungry Battle Turtles

### Example server for the Generic 2.5D MMO Client

Hungry Battle Turtles is the example game that ships with this project. It demonstrates how a game can be written for the client described in the [client spec](../../specs/general.md). It is intentionally non-optimized: clarity over performance.

Gameplay, world layout, and match rules are in [gameplay.md](gameplay.md).

## Architecture

The example implements the four servers the client expects. Each has its own spec:

| Server | Responsibility |
| ------ | -------------- |
| [Game server](game-server.md) | Login/logout, game queueing; hands out addresses of the other servers |
| [Play server](play-server.md) | Source of truth for players and other moving things, including bullets |
| [World server](world-server.md) | Source of truth for the square grid |
| [Asset server](asset-server.md) | Simple web server hosting the turtle 3D model |

The messages between the servers and the client are listed in [messages.md](messages.md).

- Written in Python 3.14.
- Uses `pyenet` for UDP (to match the client's `ENetConnection`) and protobuf for packets.
- All four servers run together as a single docker-compose deployment.

## Memory Management

Python's garbage collector can cause problems over time when a long-running server keeps creating and discarding objects. To avoid that, the servers keep their game state in preallocated, fixed-size storage:

- Use singletons where possible for server state, such as the play server's [view of the land](play-server.md#view-of-the-land).
- Use "static" arrays that are filled in once, at startup. Changing world or player values then updates existing entries in place instead of allocating new objects on the heap.
- Every list has a fixed maximum size and is filled to that size at startup. Unused entries are marked as unused instead of being deleted, and new items reuse a marked entry instead of adding a new object. For example, a game's player list holds 400 entries from the start, and a player leaving just marks its entry as free.
- List sizes are worked out from the config values. For example, the bullet array size is max players × (bullet lifetime ÷ shot delay): 400 × (5 ÷ 1) = 2000 bullets. Bullet speed only changes how far bullets travel, not how many exist at once.

## TimeSlices

The example runs at **96 TimeSlices per second**, which is 3 TimeSlices per frame at 32 frames per second. See [Time and Movement](../../specs/general.md#time-and-movement) in the client spec for how TimeSlices and step delays work.

- 96 is the smallest multiple of 32 that divides evenly by every turtle speed in the [growth table](gameplay.md#growth) (24, 16, 12, 8, 6, 4, 3, and 2 world units per second), so every speed is a whole number of TimeSlices per step.
- The fastest possible speed is 96 world units per second (one step every TimeSlice), which leaves room for bullets to move much faster than turtles.
- Every server handler that advances the game takes the number of elapsed TimeSlices and makes up any it missed (see [Missed TimeSlices](../../specs/general.md#missed-timeslices)).
- With up to 400 turtles and 2000 bullets, a handler should only do work for things whose step countdown runs out, not check every thing on every TimeSlice.

## Configuration

Most numbers are read from a TOML config file when a server starts instead of being written into the code. The servers read it with Python's built-in `tomllib` module. The config includes:

- World size, launch ring depth, and moat width
- TimeSlices per second (96)
- Game length (15 minutes), max players, NPC fill target (40), and NPC respawn cutoff (300)
- Pellet count, pellet FP values, and death-drop levels
- The growth table: FP thresholds, diameters, speeds, and bullet sizes
- Starting LP, bullet lifetime, bullet speed, and shot delay
- Update table size, view radius, the controls timeout (16 frames), the hello interval (1 second), and the client silence timeout (3 seconds)

All four servers share one file, `example_server/config.toml`. The docker-compose file mounts it read-only into each server's container. The client never reads this file; it gets the values it needs from the game server (see [Game Settings](messages.md#game-settings)).

## Client Customization (`unique` directory)

The example server includes a `unique` directory to symlink or copy into the client's `client/unique` directory. It contains the assets, scenes, and GDScript the client needs to play Hungry Battle Turtles, including every asset except the turtle's 3D model (see [Assets](#assets)).

> TODO: List what goes in `unique` (scenes, scripts, asset manifest, translations).

## Assets

Assets follow the client's formats: `.glb` for 3D, `.webp` for 2D, and `.ogg` for audio.

To save bandwidth during testing, every asset is built into the game binary through the `unique` directory, with one exception:

- **Turtle 3D model (`.glb`):** downloaded from the asset server. It is a token example of how a game can serve assets that way.

> TODO: List the asset set (turtle model, terrain, UI, sounds).

## Running Locally

> TODO: docker-compose commands, required ports, and how to point the client at a local game server.

## Deploying to Google Cloud

> TODO: Step-by-step Google Cloud deployment instructions.

The author tests on Google Cloud but does not run a public instance. Anyone who wants to host a live example can leave a comment in GitHub Issues; players can then enter that domain into the client.
