# Spec Delta

## Purpose

Defines how the service resolves its own operational settings (server list
location and log verbosity) from built-in defaults and environment variables,
so operators can configure it without rebuilding.

## ADDED Requirements

### Requirement: Server list path is configurable

The service SHALL read its server list from the path given by the
`SERVERS_JSON_PATH` environment variable, and from `servers.json` in the
working directory when the variable is unset or empty.

#### Scenario: Default path

- **WHEN** the service starts with `SERVERS_JSON_PATH` unset
- **THEN** it loads the server list from `servers.json` in the working directory

#### Scenario: Overridden path

- **WHEN** the service starts with `SERVERS_JSON_PATH=/etc/connect/servers.json`
- **THEN** it loads the server list from `/etc/connect/servers.json`

#### Scenario: Missing file at the configured path

- **WHEN** the service starts and no readable file exists at the resolved path
- **THEN** it logs an error naming the path and exits without listening

### Requirement: Log level is configurable

The service SHALL set its log verbosity from the `LOG_LEVEL` environment
variable, accepting `debug`, `info`, `warn` and `error` (case-insensitive), and
SHALL default to `debug` when the variable is unset or empty.

#### Scenario: Default log level

- **WHEN** the service starts with `LOG_LEVEL` unset
- **THEN** debug-level messages are logged, as before this change

#### Scenario: Raised log level

- **WHEN** the service starts with `LOG_LEVEL=warn`
- **THEN** debug and info messages are not logged and warn and error messages are

#### Scenario: Case-insensitive value

- **WHEN** the service starts with `LOG_LEVEL=INFO`
- **THEN** it logs at info level

### Requirement: Invalid settings fail startup

The service SHALL refuse to start when a setting has an invalid value, and
SHALL report which setting was invalid and what values are accepted.

#### Scenario: Unknown log level

- **WHEN** the service starts with `LOG_LEVEL=verbose`
- **THEN** it logs an error identifying `LOG_LEVEL` and the accepted values, and exits without listening

### Requirement: Unconfigured behavior is unchanged

The service SHALL behave exactly as it did before environment configuration
existed when none of its configuration environment variables are set.

#### Scenario: No environment configuration

- **WHEN** the service starts with no configuration variables set and a valid `servers.json` in the working directory
- **THEN** it logs at debug level, loads `servers.json`, and serves the menu as before
