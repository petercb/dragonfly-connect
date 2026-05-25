# Tech Stack

## Language & Runtime

- **Go 1.26+** (see `go.mod` for exact version)
- Single-module project at repository root

## Core Dependencies

| Package | Purpose |
|---------|---------|
| `github.com/df-mc/dragonfly` | Bedrock server framework (networking, forms, player API) |
| `github.com/sandertv/gophertunnel` | Minecraft Bedrock protocol (indirect, via Dragonfly) |
| `github.com/df-mc/goleveldb` | LevelDB world/player storage (indirect) |

## Build & Release

| Tool | Purpose |
|------|---------|
| `go build ./` | Compile binary |
| GoReleaser (`.goreleaser.yaml`) | Cross-compile, Docker image, GitHub release |
| CircleCI (`.circleci/config.yml`) | CI pipeline — test, draft release, tag release |
| Docker multi-arch (`linux/amd64`, `linux/arm64`) | Container image via `ghcr.io/petercb/dragonfly-connect` |

## Linting & Formatting

| Tool | Config |
|------|--------|
| golangci-lint v2 | `.golangci.yaml` — enables bodyclose, gocognit, gocritic, govet (shadow), misspell, revive, sloglint, testifylint, unconvert, unparam |
| gofumpt + goimports | Formatter (via golangci-lint) |
| pre-commit | `.pre-commit-config.yaml` — yamllint, codespell, markdownlint-cli2, yamlfmt, circleci_validate |

## Common Commands

```bash
# Run locally
go run .

# Build
go build ./

# Test (with race detector)
go test -race -covermode=atomic ./...

# Lint
golangci-lint run

# Smoke test (CI)
bash scripts/ci-smoke.sh

# Pre-commit hooks (all checks)
pre-commit run --all-files
```

## Configuration

- `servers.json` — server list (name, address, image URL per entry)
- Environment variables via `go-envconfig` (planned/documented in tech spec)
- `log/slog` structured logging to stdout

## CI Pipeline (CircleCI)

1. **test** — `go test -race`, `go build`, smoke test
2. **draft-release** (main branch only) — semantic-release creates GitHub pre-release
3. **go-build-release** (tags only) — GoReleaser builds binaries + Docker image, publishes to GHCR
