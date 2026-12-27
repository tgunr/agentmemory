---
type: CommandRun
title: Himalaya envelope list failed on unsupported --folder flag
description: Attempted to list Gmail INBOX envelopes with himalaya; the CLI returned a usage error.
resource: agentmemory://observation/obs_mxzs9owo_22b729ceab9b
tags: ["himalaya CLI", "mail envelope listing", "command usage error", "Unix pipe exit-code masking", "commandrun"]
timestamp: 2026-12-23T07:00:24.792544+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 3
confidence: 1
---
# Summary

The agent tried to list Gmail inbox messages using himalaya but passed an unsupported --folder flag. The CLI usage shown only accepts the account argument for envelope list, so the requested inbox listing did not execute successfully.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 15 2>&1 | tail -40
- Himalaya rejected --folder with "error: unexpected argument '--folder' found".
- Reported usage was "himalaya envelope list --account <NAME>" without a folder option.
- Tool status was ok and reported exit_code 0 despite the himalaya error, likely because the pipeline ended with tail.

## Concepts
- himalaya CLI
- mail envelope listing
- command usage error
- Unix pipe exit-code masking

_Importance: 3 · Confidence: 1_
