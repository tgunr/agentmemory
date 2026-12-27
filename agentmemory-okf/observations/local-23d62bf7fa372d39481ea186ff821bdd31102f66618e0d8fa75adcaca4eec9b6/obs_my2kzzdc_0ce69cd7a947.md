---
type: CommandRun
title: Ran himalaya envelope list --help to inspect CLI options
description: Terminal command executed via tool hook, status ok, 207ms
resource: agentmemory://observation/obs_my2kzzdc_0ce69cd7a947
tags: ["CLI help inspection", "himalaya email client", "envelope list command", "commandrun"]
timestamp: 2026-12-25T06:00:13.008822+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 3
confidence: 1
---
# Summary

The agent invoked the himalaya CLI help for the envelope list subcommand to understand its options. The output documents flags for mailbox selection, pagination, table width, recipient rendering, attachment detection, config/account/backend overrides, JSON output, and log level filtering. This establishes the available parameters for listing email envelopes in subsequent automation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2>&1
- Exit status: ok, no error, duration 207ms
- Task ID: cron:4146a8cc1cca:b81bc5a62d2f46f38c0c06cb076a4b2a
- Supported backends: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Default page is 1; hard fallback page size is 25 when config is unset
- Default backend selection is auto

## Concepts
- CLI help inspection
- himalaya email client
- envelope list command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
