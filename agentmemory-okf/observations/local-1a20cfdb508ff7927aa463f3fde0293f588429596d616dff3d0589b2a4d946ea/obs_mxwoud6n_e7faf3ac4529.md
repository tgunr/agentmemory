---
type: CommandRun
title: himalaya envelope list rejects positional folder arguments
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxwoud6n_e7faf3ac4529
tags: ["himalaya CLI", "email envelope listing", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-21T03:01:12.383204+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from Junk folders on two accounts using the himalaya CLI, but both invocations failed because envelope list does not accept positional folder arguments—only options. The shell pipeline masked the failures with an exit code of 0. This indicates the correct himalaya syntax requires a folder flag rather than a positional argument.

## Facts
- Command ran in ~/.hermes/cache/scratch using /opt/homebrew/bin/himalaya
- Two invocations attempted: iCloud default account "Junk" folder and Gmail account "[Gmail]/Junk" folder
- Both commands failed with: error: unexpected argument 'Junk' found and error: unexpected argument '[Gmail]/Junk' found
- himalaya envelope list usage displays only [OPTIONS], indicating no positional folder argument is supported
- Exit code was 0, duration 311ms, is_error false

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.hermes/cache/scratch`

_Importance: 4 · Confidence: 1_
