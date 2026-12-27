---
type: Search
title: Located hermes config set command handler
description: Search for def _cmd_config_set in hermes_cli/config.py
resource: agentmemory://observation/obs_muo2fran_cfcc20b2afdd
tags: ["Python CLI", "hermes_cli config command", "fail-closed write guard", "set_config_value", "CLI usage and exit handling", "search"]
timestamp: 2026-09-30T12:12:42.860956+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

A search for the config set handler in hermes_cli/config.py returned a truncated, lower-bound result of 81 matches. The visible code shows _cmd_config_set validates arguments and delegates writes through _run_write_command, which converts RuntimeError from the fail-closed write guard into a clean CLI error. This clarifies the config set flow and suggests narrowing the search or using offset=60 for remaining matches.

## Facts
- Search queried pattern def _cmd_config_set in /Users/davec/.hermes/hermes-agent/hermes_cli/config.py with context 40 and limit 60; reported total_count 81 but truncated, with total_count_is_lower_bound true.
- _cmd_config_set is defined at line 3899; it reads args.key and args.value, calls _usage_exit with _USAGE_SET when key is missing or value is None, otherwise calls _run_write_command with set_config_value, key, value, and the boolean value of args.force.
- _run_write_command at lines 3870-3876 invokes the supplied writer and catches RuntimeError, calling _exit_invalid with a failure message; this surfaces the fail-closed write guard error as a clean CLI error instead of a traceback.
- _USAGE_SET at lines 3882-3886 documents hermes config set with optional --force; force skips the unknown-key notice for unrecognized keys and allows a scalar to replace a whole mapping section.
- _usage_exit at lines 3859-3867 prints usage and examples then calls sys.exit(1).

## Concepts
- Python CLI
- hermes_cli config command
- fail-closed write guard
- set_config_value
- CLI usage and exit handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
