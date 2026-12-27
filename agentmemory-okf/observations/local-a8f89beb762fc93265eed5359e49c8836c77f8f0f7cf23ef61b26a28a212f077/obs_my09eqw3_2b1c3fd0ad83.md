---
type: CommandRun
title: Himalaya envelope list failed on unsupported --folder flag
description: Cron task 4146a8cc1cca attempted to list INBOX mail; CLI rejected the --folder argument with exit code 2
resource: agentmemory://observation/obs_my09eqw3_2b1c3fd0ad83
tags: ["himalaya CLI", "envelope list command", "CLI unexpected argument error", "mail inbox listing", "commandrun"]
timestamp: 2026-12-23T15:00:14.115900+00:00
source: agentmemory
session_id: local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077
importance: 3
confidence: 1
---
# Summary

A scheduled task tried to fetch the 20 newest messages from the INBOX using the himalaya mail CLI. The invocation failed immediately because the CLI did not recognize --folder, so nothing was listed and the step errored out. The next step would be to drop --folder (or check `himalaya envelope list --help` for supported filtering flags) and retry.

## Facts
- Command `/opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 20` exited with code 2 and produced no mail data.
- Error message: "error: unexpected argument '--folder' found"; usage output shows only `envelope list --account <NAME>`.
- The installed himalaya CLI (macOS path under /opt/homebrew) does not accept a --folder flag for envelope list, suggesting an older CLI version or a different flag scheme.

## Concepts
- himalaya CLI
- envelope list command
- CLI unexpected argument error
- mail inbox listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
