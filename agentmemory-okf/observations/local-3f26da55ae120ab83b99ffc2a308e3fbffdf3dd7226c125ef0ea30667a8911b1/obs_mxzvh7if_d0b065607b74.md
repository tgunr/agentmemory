---
type: Error
title: Himalaya envelope list failed on unsupported --folder flag
description: Cron email command exited with code 2 due to invalid CLI argument
resource: agentmemory://observation/obs_mxzvh7if_d0b065607b74
tags: ["Himalaya CLI", "email inbox listing", "CLI argument validation", "error"]
timestamp: 2026-12-23T08:30:14.343975+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 2
confidence: 1
---
# Summary

An email inbox listing command attempted to pass --folder to himalaya envelope list, but the installed CLI does not support that flag. The command failed immediately, so no envelope list was returned. This suggests the folder option must be supplied differently or via another himalaya subcommand or flag.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25 2>&1
- The himalaya CLI rejected --folder with: error: unexpected argument '--folder' found
- Usage shown: himalaya envelope list --account <NAME>
- Exit code was 2 and status was error

## Concepts
- Himalaya CLI
- email inbox listing
- CLI argument validation

_Importance: 2 · Confidence: 1_
