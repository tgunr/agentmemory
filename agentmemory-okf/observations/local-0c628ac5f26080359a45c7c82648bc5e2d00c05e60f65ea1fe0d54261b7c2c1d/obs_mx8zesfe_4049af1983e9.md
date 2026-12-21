---
type: FileRead
title: Read lifecycle_guard.py profile and launchctl guard logic
description: Inspection of cron lifecycle guard code around lines 240-310
resource: agentmemory://observation/obs_mx8zesfe_4049af1983e9
tags: ["Python regular expressions", "Hermes gateway lifecycle guard", "CLI profile override parsing", "launchctl job lifecycle", "shell command safety", "fileread"]
timestamp: 2026-12-04T12:50:33.194113+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The read exposed lifecycle_guard.py logic for blocking self-targeting gateway restarts and stop commands while allowing legitimate fleet operations. The key distinction is profile-aware matching for hermes CLI commands and label/verb matching for launchctl when no profile identity is available.

## Facts
- Read /Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py with offset 240 and limit 70; output covered regex definitions and guard constants.
- Branch A2 pattern targets hermes gateway restart/stop with a profile selector; it captures the named profile and blocks only when that profile equals the profile running the guard.
- The pattern accepts --profile=value and -p/--profile followed by a value, allows global flags between selector and subcommand, uses possessive token/space runs, and intentionally does not cap flag count to avoid permitting long self-stops.
- Start remains excluded from lifecycle blocking, matching Branch A; sibling-profile restarts are legitimate fleet operations and are not blocked.
- Comments reference issue #78028 for sibling-profile fleet behavior and #129281 for avoiding ambiguous -- flag splitting.
- Branch B detects launchctl verbs kickstart, unload, load, stop, restart, bootout, kill, disable, or remove together with an hermes-gateway label in a single line; without profile identity it does not block to preserve sibling restarts.
- Guard constants include shell executables sh, bash, dash, ksh, zsh; shell options with values -O, +O, -o, +o; command flags -c and --command; max referenced script bytes 1048576; max script depth 8; control characters include semicolon, ampersand, pipe, and parentheses; cloud placeholder markers are Mobile Documents and CloudStorage.
- A conservative data-argument rule excludes executables whose arguments are search patterns, SQL, or log filters such as awk, sed, echo, printf, and mysql from treating argument text as executable.

## Concepts
- Python regular expressions
- Hermes gateway lifecycle guard
- CLI profile override parsing
- launchctl job lifecycle
- shell command safety

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`

_Importance: 5 · Confidence: 1_
