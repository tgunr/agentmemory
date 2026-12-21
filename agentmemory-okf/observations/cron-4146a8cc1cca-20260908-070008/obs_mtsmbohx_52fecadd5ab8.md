---
type: CommandRun
title: Himalaya CLI rejected config subcommand
description: Terminal tried to access mail account configuration with himalaya
resource: agentmemory://observation/obs_mtsmbohx_52fecadd5ab8
tags: ["Himalaya CLI", "command-line subcommand error", "mail client CLI", "commandrun"]
timestamp: 2026-09-08T12:00:47.297753+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_070008
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to use `himalaya config accounts` to inspect mail account configuration, but Himalaya did not recognize `config` as a subcommand. This suggests the CLI syntax or installed version differs from the expected usage, and the intended configuration action likely did not run.

## Facts
- Command run: `himalaya config accounts 2>&1 | head -80`.
- Himalaya returned: `error: unrecognized subcommand 'config'`.
- Output showed usage: `himalaya [OPTIONS] [COMMAND]` and suggested trying `--help`.
- The terminal result reported exit_code 0 despite the error message.

## Concepts
- Himalaya CLI
- command-line subcommand error
- mail client CLI

_Importance: 2 · Confidence: 1_
