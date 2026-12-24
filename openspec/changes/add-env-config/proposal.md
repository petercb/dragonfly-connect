# Proposal

## Why

The service's only settings are hardcoded: the server list is always read from
`./servers.json` and the log level is fixed at debug. That is awkward in
containers (where the working directory and mounted paths vary) and noisy in
production. `docs/technical.md` already plans layered configuration
(default → environment) using `github.com/sethvargo/go-envconfig`; this change
delivers it, starting with the two settings that exist today.

## What Changes

- Add `github.com/sethvargo/go-envconfig` as a dependency.
- Introduce a service settings struct resolved from environment variables, with
  defaults that preserve current behavior:
  - `SERVERS_JSON_PATH` — path to the server list (default `servers.json`).
  - `LOG_LEVEL` — `debug`, `info`, `warn` or `error` (default `debug`, as today).
- `main.go` uses these settings instead of the hardcoded path and log level;
  invalid values (e.g. an unknown `LOG_LEVEL`) fail startup with a clear error.
- Add the project's first tests, covering default and override resolution.
- Document the variables in `README.md`.

Out of scope: handling a `srv.Listen()` error (dragonfly v0.11.6's `Listen()`
returns nothing, and the `Config()` error is already handled), Dragonfly's own
server settings, and any change to the `servers.json` schema.

## Capabilities

### New Capabilities

- `runtime-configuration`: how the service resolves its own settings (server
  list path, log level) from defaults and environment variables.

### Modified Capabilities

None. No specs exist yet in `openspec/specs/`.

## Impact

- Code: `main.go`, `config.go`, new `config_test.go` (flat `package main` kept).
- Dependencies: adds `github.com/sethvargo/go-envconfig` to `go.mod`/`go.sum`.
- Docs: `README.md`; `docs/technical.md` already describes this plan.
- Behavior with no environment set is unchanged.
