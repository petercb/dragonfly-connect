# Project Structure

```
dragonfly-connect/
├── main.go              # Entry point — server setup, accept loop, form dispatch
├── config.go            # Config types (ServerConfig, Config) and JSON loader
├── form.go              # ServerListForm (Submit handler) + CreateServerMenu builder
├── servers.json         # Runtime config — list of target servers [{name, address, image}]
├── go.mod / go.sum      # Module definition and dependency lock
├── Dockerfile           # Multi-stage Alpine build for container image
├── .goreleaser.yaml     # GoReleaser config (cross-compile, Docker, GitHub release)
├── .circleci/
│   └── config.yml       # CI pipeline (test → release → Docker publish)
├── scripts/
│   └── ci-smoke.sh      # Smoke test: startup, UDP bind, graceful SIGTERM stop
├── docs/
│   ├── PRD.md           # Product requirements document
│   ├── technical.md     # Technical specification
│   ├── architecture.mermaid
│   ├── status.md
│   ├── agent_rules.md
│   └── unit_testing_guideline.md
├── .kiro/
│   └── steering/        # AI assistant steering rules (this directory)
├── world/               # Dragonfly world data (LevelDB) — runtime artifact
├── players/             # Dragonfly player data (LevelDB) — runtime artifact
└── resources/           # Resource packs (currently empty)
```

## Conventions

- **Flat layout**: All application code lives at the package root (`package main`). No `cmd/` or `internal/` subdirectories — the project is intentionally small.
- **Tests alongside code**: Test files use `_test.go` suffix in the same directory (e.g., `config_test.go`).
- **Runtime data ignored**: `world/`, `players/`, and binary artifacts are gitignored or ephemeral.
- **Config separation**: Server list is pure data (`servers.json`), not compiled in.
- **Single responsibility per file**: `config.go` = loading, `form.go` = UI/transfer, `main.go` = wiring.
