# Design

## Context

`main.go` hardcodes `loadConfig("servers.json")` and a debug-level `slog`
handler. `config.go` holds only the `servers.json` types and loader. There are
no tests yet. The project is a flat `package main` and intentionally small.
`docs/technical.md` plans layered configuration (default → environment) with
`go-envconfig`. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**

- One typed settings struct resolved once at startup, before the logger exists
  where possible, so every later step uses it.
- Resolution logic testable without touching the real process environment.

**Non-Goals:**

- A JSON/file layer for service settings. `servers.json` stays the server list
  only; the "JSON" layer in `docs/technical.md` is not needed for two settings.
- Configuring Dragonfly's own settings (listen address, etc.).
- Hot reload.

## Decisions

- **Separate `Settings` from `Config`.** `Config` remains the `servers.json`
  content; a new `Settings` struct (`ServersPath`, `LogLevel`) carries the
  environment-derived values. Keeps the file schema and service settings from
  being conflated. Alternative: add fields to `Config` — rejected because the
  env settings include the path to that very file.
- **Use `envconfig.ProcessWith` with a lookuper.** Production passes
  `envconfig.OsLookuper()`; tests pass `envconfig.MapLookuper(...)`, so tests
  need no `t.Setenv`. Alternative: `t.Setenv` — works but serializes tests and
  leaks global state.
- **Defaults via struct tags** (`env:"SERVERS_JSON_PATH, default=servers.json"`,
  `env:"LOG_LEVEL, default=debug"`), keeping defaults beside their names.
- **Parse `LOG_LEVEL` into `slog.Level`** in `LoadSettings` using
  `slog.Level.UnmarshalText` (accepts case-insensitive names). Rejecting bad
  values in that function keeps failure at startup. Accepted values beyond the
  four named in the spec (e.g. `debug+2`) are an incidental stdlib behavior and
  are not promised.
- **Startup order in `main`:** resolve settings first; if that fails, log with
  a default-level fallback logger and exit; otherwise build the real logger
  from the settings.
- **Empty value == unset**, because container tooling often passes empty
  variables. Handled by `envconfig`'s default behavior (confirm during
  implementation; add an explicit check if it differs).

## Risks / Trade-offs

- [`go-envconfig` API differs from assumed names] → Verify against current docs
  when adding the dependency (task 1.1) before writing code against it.
- [Logger doesn't exist when settings fail to load] → Use a temporary
  default-level handler for that one error, then exit.
- [Behavior change for deployments that set `LOG_LEVEL` for other reasons] →
  Low; the default remains debug, and the variable is documented in the README.
