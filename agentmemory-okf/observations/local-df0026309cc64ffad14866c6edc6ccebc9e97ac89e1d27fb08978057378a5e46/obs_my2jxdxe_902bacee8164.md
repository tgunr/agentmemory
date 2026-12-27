---
type: Error
title: himalaya envelope list rejects --folder argument
description: Terminal command failed due to invalid CLI flag
resource: agentmemory://observation/obs_my2jxdxe_902bacee8164
tags: ["himalaya CLI", "email envelope listing", "command-line argument validation", "error"]
timestamp: 2026-12-25T05:30:12.290717+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from the INBOX folder using the himalaya CLI, but the envelope list subcommand does not accept a --folder flag. The tool's usage only supports --account <NAME>, so folder-scoped envelope listing is not available through this command. Despite the error text, the process exited with code 0.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 15
- Error returned: unexpected argument '--folder' found
- Valid usage: himalaya envelope list --account <NAME>
- Exit code: 0, duration: 215ms, tool: terminal

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument validation

_Importance: 3 · Confidence: 1_
