---
type: CommandRun
title: himalaya message help command exited with code 2
description: Terminal command ran himalaya message read --help and export --help
resource: agentmemory://observation/obs_my3264ls_0b77ef85a38b
tags: ["CLI help", "himalaya email client", "exit code", "commandrun"]
timestamp: 2026-12-25T14:00:53.200987+00:00
source: agentmemory
session_id: local-6e744b271a4508b3b007d16c1af6cd4a9fe5510407117d557a169daf2cdfd8af
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya message read --help and himalaya message export --help with a 10-second timeout. The command failed with exit code 2, but partial help output was captured describing message reading options such as --raw, --json, --seen, mailbox aliases, and account/backend configuration for the himalaya email CLI.

## Facts
- Command: himalaya message read --help; himalaya message export --help
- Exit code: 2 (error)
- Error message: exit 2
- Duration: 424ms
- Tool call ID: call_4266c466976842478886769b72b4f7aa
- Task ID: cron:a9b330e497a5:d7b8043fc9524f8f8dd16f317e5c23a6
- Partial output captured: help text for himalaya message read including --raw, --json, --seen, -m/--mailbox, -c/--config, -a/--account, -b/--backend options

## Concepts
- CLI help
- himalaya email client
- exit code

_Importance: 3 · Confidence: 1_
