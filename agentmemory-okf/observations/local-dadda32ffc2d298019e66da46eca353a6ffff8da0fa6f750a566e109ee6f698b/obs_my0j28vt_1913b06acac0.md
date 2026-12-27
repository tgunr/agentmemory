---
type: CommandRun
title: himalaya envelope list command failed due to invalid 'after' argument
description: Attempted to list emails after 2026-12-21 using unsupported syntax
resource: agentmemory://observation/obs_my0j28vt_1913b06acac0
tags: ["himalaya CLI", "email envelope listing", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-23T19:30:27.065438+00:00
source: agentmemory
session_id: local-dadda32ffc2d298019e66da46eca353a6ffff8da0fa6f750a566e109ee6f698b
importance: 2
confidence: 1
---
# Summary

The agent attempted to list recent emails using himalaya with a date filter syntax ('after 2026-12-21') that is not supported by the CLI. The command failed with an argument parsing error, indicating the date filtering approach needs to be revised.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 after 2026-12-21
- Error: unexpected argument 'after' found
- himalaya envelope list accepts OPTIONS only, not positional date filters like 'after'

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument syntax

_Importance: 2 · Confidence: 1_
