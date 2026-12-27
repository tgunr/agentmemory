---
type: CommandRun
title: Himalaya envelope list help output
description: Ran `himalaya envelope list --help` to inspect CLI options
resource: agentmemory://observation/obs_my38ktzw_c7ea1df773a8
tags: ["himalaya email client", "CLI envelope list", "command-line help", "commandrun"]
timestamp: 2026-12-25T17:00:16.988441+00:00
source: agentmemory
session_id: local-31413c47c5de16941cd2e7f23da773b03cbfd1cefbe3ef0ddb9eaf045d71b79b
importance: 3
confidence: 1
---
# Summary

The terminal tool successfully ran `himalaya envelope list --help`, displaying the CLI help for listing email envelopes. The output documents available options, defaults, and behaviors for the himalaya email client's envelope listing subcommand.

## Facts
- Command executed with exit code 0 and no error
- Command duration was 217ms
- Task ID: cron:4146a8cc1cca:e302d26f31a342cbb83f2ea9547a08ed
- `himalaya envelope list` lists envelopes ordered by date descending
- Options include: --mailbox (-m), --page (-p), --page-size (-s), --max-width (-w), --recipient (-r), --has-attachment, --config (-c)
- Default page number is 1; hard fallback page size is 25 when config is unset
- `--recipient` renders To: instead of From:, useful for sent folders
- `--has-attachment` is opt-in due to potential extra backend lookup per envelope

## Concepts
- himalaya email client
- CLI envelope list
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
