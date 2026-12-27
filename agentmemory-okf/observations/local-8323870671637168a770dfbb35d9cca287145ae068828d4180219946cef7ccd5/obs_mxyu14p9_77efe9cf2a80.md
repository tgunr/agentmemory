---
type: CommandRun
title: Himalaya envelope list rejected unsupported --folder flag
description: Attempted to list Junk folder envelopes
resource: agentmemory://observation/obs_mxyu14p9_77efe9cf2a80
tags: ["Himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-22T15:01:58.413993+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

The command attempted to list envelopes from the Junk folder using a --folder flag, but this version of Himalaya does not support that argument. The failure indicates folder selection must be done differently or is unavailable in this CLI version.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk --page-size 20
- Himalaya CLI returned: error: unexpected argument '--folder' found
- Usage reported: himalaya envelope list --account <NAME>
- Exit code was 0 despite the CLI error message

## Concepts
- Himalaya CLI
- email envelope listing

_Importance: 2 · Confidence: 1_
