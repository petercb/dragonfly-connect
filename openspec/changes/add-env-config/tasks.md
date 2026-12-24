# Tasks

## 1. Settings from the environment

- [ ] 1.1 Add `github.com/sethvargo/go-envconfig` (check current docs for the API first) and verify `go build ./` and `go mod tidy` leave a clean diff
- [ ] 1.2 Write failing tests in `config_test.go` for the spec scenarios: defaults, `SERVERS_JSON_PATH` override, `LOG_LEVEL` override and case-insensitivity, empty values treated as unset, and an invalid `LOG_LEVEL` returning an error naming `LOG_LEVEL` and the accepted values; verify they fail for the right reason with `go test -race -run Settings ./...`
- [ ] 1.3 Implement `Settings` and `LoadSettings` (lookuper-based) in `config.go` and verify the tests from 1.2 pass with `go test -race ./...`

## 2. Wire into the service

- [ ] 2.1 Update `main.go` to resolve settings first, build the logger from `LogLevel`, load the server list from `ServersPath`, and exit with an error log on invalid settings or a missing file; verify with `go build ./` and `golangci-lint run`
- [ ] 2.2 Update the "ready" smoke path if needed and verify `bash scripts/ci-smoke.sh` passes with no environment set, and passes with `SERVERS_JSON_PATH` pointing at a copy of `servers.json` in another directory
- [ ] 2.3 Document `SERVERS_JSON_PATH` and `LOG_LEVEL` (names, defaults, accepted values) in `README.md`, including a Docker `-e` example, and verify with `markdownlint-cli2 README.md` and `codespell`

## 3. Wrap-up

- [ ] 3.1 Run the full pre-commit suite (`pre-commit run --all-files`) and `go test -race -covermode=atomic ./...` and verify both pass
- [ ] 3.2 Update `AGENTS.md` so the go-envconfig note says it is in use (settings struct, variables) rather than planned, and verify the text matches the code

## Workflow follow-up

- Archive the change after review so `runtime-configuration` merges into `openspec/specs/`.
