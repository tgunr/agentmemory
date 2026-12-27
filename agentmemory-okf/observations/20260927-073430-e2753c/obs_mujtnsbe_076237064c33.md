---
type: CommandRun
title: Check kilo CLI tool and condense command availability
description: Verified kilo is a Node.js script at ~/.local/bin/kilo (v7.5.14)
resource: agentmemory://observation/obs_mujtnsbe_076237064c33
tags: ["kilo CLI", "condense command", "CLI help inspection", "commandrun"]
timestamp: 2026-09-27T12:55:56.182047+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

Inspected the kilo CLI binary and tested whether a condense/compact/summarize subcommand is documented. The tool is a Node.js script (v7.5.14); the condense command exists but its help output is just ASCII banner art, and top-level help did not surface condense-related keywords via grep.

## Facts
- ~/.local/bin/kilo is a /usr/bin/env node script (ASCII text executable)
- kilo version 7.5.14, run_id 061a77be-27f7-4427-a0d1-acc06f0d2390
- `kilo condense --help` runs but outputs only banner art, no usage text in first 5 lines
- grep for "condense|compact|summar" in `kilo --help` returned no matching lines

## Concepts
- kilo CLI
- condense command
- CLI help inspection

## Files
- `/Users/davec/.local/bin/kilo`

_Importance: 2 · Confidence: 1_
