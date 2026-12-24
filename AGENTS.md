# AGENTS.md

Guidance for AI coding agents working in this repository. Agent-specific files
(e.g. `CLAUDE.md`) should reference this file rather than duplicate it.

## Project

`dragonfly-connect` is a small Minecraft Bedrock proxy/hub built on the
[Dragonfly](https://github.com/df-mc/dragonfly) library. A player joins, gets a
form menu of servers from `servers.json`, and picking one **transfers** them to
that `host:port`. There is deliberately no game logic and no auth (target
servers handle that). Keep it small and hackable. See `README.md` and
`docs/PRD.md` for scope.

## Commands

```bash
go run .                                   # run (reads ./servers.json from the CWD)
go build ./                                # build ./dragonfly-connect
go test -race -covermode=atomic ./...      # all tests (as CI does)
go test -race -run TestName ./...          # a single test
golangci-lint run                          # lint (v2, config in .golangci.yaml)
go build ./ && bash scripts/ci-smoke.sh    # smoke test: starts binary, waits for ready log, checks UDP :19132, SIGTERM
pre-commit run --all-files                 # yamllint, yamlfmt, markdownlint, golangci-lint, circleci validate, ...
```

There are currently no `_test.go` files. Put tests next to the code they cover
using the stdlib `testing` package (see `docs/unit_testing_guideline.md`).

## Architecture

Single flat `package main` at the repo root (intentionally no `cmd/` or
`internal/`):

- `main.go` — wiring: load config, build the Dragonfly server with
  `server.DefaultConfig()`, `Listen()`, then loop on `srv.Accept()` and send
  each joining player the menu form. The log line `BedrockConnect ready!` is
  matched by `scripts/ci-smoke.sh`; don't change it without updating the script.
- `config.go` — `ServerConfig{name,address,image}` / `Config` and the JSON loader.
- `form.go` — `CreateServerMenu` builds a `form.Menu` with one button per
  server; `ServerListForm.Submit` maps the pressed button back to a server **by
  button text (`Name`)** and calls `p.Transfer(address)`, disconnecting the
  player with an error message on failure.

Configuration today is only `servers.json` (path hardcoded). `go-envconfig`
(`github.com/sethvargo/go-envconfig`) is the **planned** mechanism for service
settings (layered default → JSON → environment, see `docs/technical.md`) but is
not a dependency yet. If service configuration is needed, use it rather than
introducing another approach.

Runtime artifacts `world/`, `players/`, `resources/`, `dist/` and the built
binary are created by Dragonfly/builds and are gitignored.

Release flow (CircleCI + GoReleaser): `test` job on every push, semantic-release
draft on `main`, tagged builds produce Linux amd64/arm64 binaries and a
multi-arch image on `ghcr.io/petercb/dragonfly-connect`.

## Validation rules

Run the tool matching what you changed, and fix all issues it reports:

| Changed | Run |
| --- | --- |
| Any text file | `codespell` (add false positives to `.codespellrc`) |
| Go | `golangci-lint run` (only after Go changes) and tests |
| `*.yml` / `*.yaml` | `yamlfmt` and `yamllint` |
| `.circleci/config.yml` | `circleci config validate` |
| `.goreleaser.yaml` | `goreleaser check` |
| `*.md` | `markdownlint-cli2` |

## Git

- `main` is the primary branch. Start each task on a new feature branch from
  it, and commit after each successful iteration/sub-task.
- Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`,
  `fix:`, `chore:`, ...). Commit messages drive semantic-release.
- Never `git push` or merge unless the user explicitly asks; those are
  reserved for the human. When the task is done, notify the user for review.

## Feature development: OpenSpec

New features and behavior changes go through [OpenSpec](https://github.com/Fission-AI/OpenSpec)
(spec-driven, config in `openspec/config.yaml`). Propose a change first
(proposal, design, specs, tasks under `openspec/changes/`), implement from its
tasks, then archive it so deltas merge into `openspec/specs/`. Use the agent's
OpenSpec skills/commands (e.g. `openspec-propose`, `openspec-apply-change`,
`openspec-archive-change`) or the `openspec` CLI. Small fixes, dependency bumps
and chores don't need a change.
