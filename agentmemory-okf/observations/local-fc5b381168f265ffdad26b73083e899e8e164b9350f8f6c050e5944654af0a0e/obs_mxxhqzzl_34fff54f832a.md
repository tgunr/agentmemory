---
type: CommandRun
title: Himalaya email search query parse error
description: Terminal command for Gmail mail search after 2026-12-19 failed to parse filters
resource: agentmemory://observation/obs_mxxhqzzl_34fff54f832a
tags: ["Himalaya CLI", "email search query syntax", "CLI option parsing", "shell pipeline", "commandrun"]
timestamp: 2026-12-21T16:30:24.177940+00:00
source: agentmemory
session_id: local-fc5b381168f265ffdad26b73083e899e8e164b9350f8f6c050e5944654af0a0e
importance: 3
confidence: 1
---
# Summary

A terminal command tried to search Gmail mail with Himalaya for messages after 2026-12-19 and a page size of 60. The Himalaya query parser rejected the `--page-size 60` option as part of the search email query, so no emails were returned. The tool reported success at the wrapper level because the pipeline exited 0, making the CLI syntax error easy to miss.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-19" --page-size 60 2>&1 | head -80 with timeout 120.
- Himalaya error: cannot parse search emails query `after 2026-12-19 --page-size 60`; at query position 18 it found '-' and expected a space between filters, `and`, `or`, or end of input.
- Tool status was ok with error_message null and is_error false, but the command output had exit_code 0 and contained the parse error, likely because the pipeline to head masked the failure.
- Himalaya suggested running with --log-level to enable more verbose logs.
- Task context: cron:4146a8cc1cca:f2a7f32a04c94fe7a05bf4d951f70e4a.

## Concepts
- Himalaya CLI
- email search query syntax
- CLI option parsing
- shell pipeline

_Importance: 3 · Confidence: 1_
