---
type: CommandRun
title: Himalaya envelope list failed due to invalid --folder flag
description: Attempted to list Junk folders for iCloud and Gmail accounts
resource: agentmemory://observation/obs_mxwouakz_14d2ebdc5fc3
tags: ["himalaya CLI", "email envelope listing", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T03:01:09.011250+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list the first 10 envelopes in the Junk folder for two email accounts (iCloud default and Gmail) using himalaya. The --folder flag is not recognized by himalaya envelope list, causing both invocations to fail with identical argument errors, though the shell exit code remained 0.

## Facts
- Command used himalaya envelope list with --folder flag for both iCloud and Gmail accounts
- Both commands returned: "error: unexpected argument '--folder' found"
- Correct usage per error output: himalaya envelope list --account <NAME>
- --folder is not a supported argument for himalaya envelope list
- Tool exit code was 0 despite command-level errors; duration 225ms

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument validation

## Files
- `/Users/davec/.hermes/cache/scratch`

_Importance: 3 · Confidence: 1_
