---
type: CommandRun
title: Himalaya email search for Smithery subject
description: Terminal command searched default account for subject "Smithery"
resource: agentmemory://observation/obs_mxztd1j1_8aa9a567d463
tags: ["himalaya CLI email client", "email envelope search", "cron scheduled task", "commandrun"]
timestamp: 2026-12-23T07:31:00.733903+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search the default email account for messages with subject "Smithery". One matching security notice from Smithery Security Team was returned, confirming the email search pipeline is functioning. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 10 "subject Smithery"
- Found email ID 370013: "Security notice: your Smithery account details" from Smithery Security Team dated 2026-12-23 01:48+00:00, size 14.49 KiB
- Exit code 0, status ok, duration 2494 ms
- Task ID: cron:4146a8cc1cca:f5a826edd50847949c6bad24e3e2501f

## Concepts
- himalaya CLI email client
- email envelope search
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
