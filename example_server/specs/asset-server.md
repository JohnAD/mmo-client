# Asset Server

Part of the [Hungry Battle Turtles example server](general.md).

The asset server is a simple web server that hosts game assets and is the source of truth for them.

## Responsibilities

- Serving the turtle 3D model (`.glb`). It is the only asset Hungry Battle Turtles downloads; every other asset is built into the game binary to save bandwidth during testing (see [Assets](general.md#assets)).

> TODO: URL layout, caching, and how the client finds and downloads the turtle model.
