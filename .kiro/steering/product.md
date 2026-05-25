# Product: dragonfly-connect

A lightweight Minecraft Bedrock Edition proxy server built with the Dragonfly library in Go.

Players connect to a single address and are presented with an in-game form menu listing configured servers. Selecting a server transfers the player to that destination. It acts as a hub/chooser so players (especially on consoles that cannot type arbitrary addresses) can reach community servers without being locked to a fixed list.

## Key Concepts

- **Server menu**: Dynamic button form generated from `servers.json` configuration
- **Transfer**: Player is handed off to the target Bedrock server via Dragonfly's transfer API
- **DNS redirect**: Clients reach the proxy by pointing a known Bedrock hostname at the proxy IP (commonly via Pi-hole or local DNS)
- **No game logic**: The proxy does not implement gameplay; target servers handle auth and world state

## Design Goals

- Minimal footprint — single static binary, no runtime dependencies
- Simple JSON configuration — no database, no admin UI
- Hackable — small codebase, easy to extend
- Dragonfly ecosystem alignment — native Go, not a Java port
