# Generic 2.5D MMO Client

A generic game client, written in Godot 4 and GDScript, for massively multiplayer online games. Any server written to target the client can use it. Each game adds its own code and assets in `client/unique`.

The project also includes an example game server, **Hungry Battle Turtles**, written in Python.

> **Status:** early design. The specs below are the current source of truth.

## Specs

**Client**

- [Client spec](specs/general.md): coordinates, protocol, servers, and platforms

**Example server (Hungry Battle Turtles)**

- [Overview](example_server/specs/general.md): architecture, memory management, configuration, and assets
- [Gameplay](example_server/specs/gameplay.md): rules, growth, fighting, world layout, and matches
- [Messages](example_server/specs/messages.md): messages between the servers and the client
- [Game server](example_server/specs/game-server.md)
- [Play server](example_server/specs/play-server.md)
- [World server](example_server/specs/world-server.md)
- [Asset server](example_server/specs/asset-server.md)

## License

MIT. See [LICENSE](LICENSE).
