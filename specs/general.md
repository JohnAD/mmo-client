# Generic 2.5D MMO Client

### With an example server: Hungry Battle Turtles

This project is a game client, written in standard Godot, that works with any massively multiplayer online game server built to target it.

## License

This project is licensed under the MIT license.

The client supports a custom embedded directory, `client/unique`, holding whatever code and assets make your game unique. To build your own game:

1. Clone this repo.
2. Add your customizations to `client/unique`.
3. Compile a custom binary and distribute it however you like (commercial, free, bundled, or otherwise).

The only requirement is to keep the license file, as the MIT license requires.

The `blank_server` and `client/unique` directories effectively act as an API. Their template contents are de minimis and are not really unique code. The example game server in `example_server`, however, IS covered by the MIT license.

The client will not compile in Godot until you put your unique code in `client/unique`.

## Technical Decisions

### Game Environment

- The game is 2.5D (mock 2D in a 3D environment) on a square block grid, where each grid corner has its own height.
- Each block is 16 × 16 **world units**. World units are the finest position resolution. For example, a 100 × 100 block world spans 1600 × 1600 world units.
- X and Y are unsigned 16-bit integers, both for block coordinates and for world-unit coordinates, and use the same scale. Because world-unit coordinates are 16-bit, the largest possible world is 4096 × 4096 blocks (65,536 ÷ 16).
- Z (corner height) is an unsigned 16-bit integer measured in world units, so 16 Z steps equal one block's width. Height is intended to be largely decorative.
- The game runs at 32 frames per second, though faster rates may be supported.
- Supported client platforms, in priority order:
  1. Linux desktop (64-bit)
  2. Windows desktop (64-bit)
  3. macOS desktop (64-bit)
- Input requires a mouse or equivalent, with left click, right click, scroll wheel, and middle click (or alt-click).
- The client is written in Godot 4.8 and scripted in GDScript. C# or other languages *might* work, but they are not a supported goal.
- Asset formats: 3D assets are `.glb`, 2D assets are `.webp`, and audio is `.ogg`. Other formats *might* work, but they are not a goal.

### Protocol

- Packets are encoded with Protocol Buffers (protobuf).
- Transport is UDP via Godot's `ENetConnection`. The Python example server uses the `pyenet` library.
- The maximum packet size is 1200 bytes.
- The protocol uses unsigned integers almost exclusively, rather than floats.

### Servers

The client connects to four servers:

- **Game server:** handles login/logout, game queueing, and similar tasks. It provides the addresses of the other three servers.
- **Play server:** the source of truth for players and other moving things.
- **World server:** the source of truth for the square grid.
- **Asset server:** a simple web server that hosts the current game assets (sounds, images, 3D files, etc.) and is the source of truth for them.

### Human Language

- The software is written and documented in English.
- The client honors `.po`/`.pot` translation files and should support both left-to-right (LTR) and right-to-left (RTL) languages.
- Source strings are English-like translation keys, not real English prose. For example, use `CREATE-ACCT-BTN`, not `Click Here to create an account`.

## Example Server

See the [example server spec](../example_server/specs/general.md) and its [gameplay spec](../example_server/specs/gameplay.md) for details.

- A set of non-optimized game servers that demonstrate how a game can be written for this client.
- All four servers run together as a single docker-compose deployment.
- Includes a `unique` directory to symlink or copy into this repo's `client/unique` directory, so the example server also ships assets, scenes, and GDScript.
- Written in Python 3.14.
- Comes with instructions for deploying it on Google Cloud.

> **Author's note:** I will test on Google Cloud but will not run a public instance. If you would like to host a live example of the service, leave a comment in GitHub Issues; players will be able to enter your domain into the client.
