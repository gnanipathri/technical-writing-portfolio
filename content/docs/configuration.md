---
title: "Configuration"
draft: false
summary: "Parameter model, environment overrides, precedence rules, and startup validation."
---

## Configuration model

The system reads configuration from a layered set of sources, evaluated in the following order of precedence:

1. Command-line arguments
2. Environment variables
3. Configuration file values
4. Built-in defaults

When the same parameter is defined at multiple levels, the highest-precedence source takes effect. No merging occurs between layers.

## Configuration file

The configuration file uses a structured key-value format. The file location is determined at startup and is not modified at runtime.

| Parameter        | Type    | Default   | Description                                      |
|------------------|---------|-----------|--------------------------------------------------|
| `output_dir`     | string  | `./out`   | Target directory for generated output.            |
| `log_level`      | string  | `info`    | Controls verbosity. Accepted: debug, info, warn, error. |
| `max_retries`    | integer | `3`       | Number of retry attempts on transient failure.    |
| `timeout`        | integer | `30`      | Request timeout in seconds.                       |
| `validate_input` | boolean | `true`    | Validates input against schema before processing. |

## Environment variables

Environment variables follow the naming convention `SYS_<PARAMETER>`, where the parameter name is uppercased and dot separators are replaced with underscores.

Example: the configuration key `output_dir` maps to `SYS_OUTPUT_DIR`.

## Validation

Configuration is validated at startup. Invalid or unrecognized parameters produce a diagnostic message and prevent the system from starting. Validation covers type constraints, required fields, and mutual exclusivity rules where applicable.

## Overrides and precedence

Runtime overrides through command-line arguments are not persisted. They apply to the current execution only. To make a change permanent, update the configuration file or the relevant environment variable.
