---
type: CommandRun
title: Check himalaya envelope list help
description: Exploring command line arguments for the himalaya CLI
resource: agentmemory://observation/obs_mtemnfs0_3932ffb494f8
tags: ["CLI arguments", "JSON output", "debugging", "himalaya", "commandrun"]
timestamp: 2026-08-29T17:01:09.404231+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the himalaya CLI to understand output formatting and debugging options. This reveals that the tool can output JSON, which is useful for automated parsing.

## Facts
- The 'himalaya envelope list' command supports two output formats: 'json' and 'plain' (default).
- '--debug' enables logs with spantrace (equivalent to RUST_LOG=debug).
- '--trace' enables verbose logs with backtrace (equivalent to RUST_LOG=trace and RUST_BACKTRACE=1).

## Concepts
- CLI arguments
- JSON output
- debugging
- himalaya

_Importance: 2 · Confidence: 1_
