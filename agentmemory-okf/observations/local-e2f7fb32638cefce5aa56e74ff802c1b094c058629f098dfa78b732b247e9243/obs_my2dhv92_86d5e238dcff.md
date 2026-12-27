---
type: CommandRun
title: himalaya envelope list --help output captured
description: Terminal command to inspect Himalaya email CLI envelope list options
resource: agentmemory://observation/obs_my2dhv92_86d5e238dcff
tags: ["Himalaya CLI email client", "envelope list command", "IMAP/JMAP email backends", "TOML configuration", "commandrun"]
timestamp: 2026-12-25T02:30:10.550694+00:00
source: agentmemory
session_id: local-e2f7fb32638cefce5aa56e74ff802c1b094c058629f098dfa78b732b247e9243
importance: 3
confidence: 1
---
# Summary

A terminal command was run to display the help for `himalaya envelope list`, revealing the CLI email client's options for listing email envelopes across multiple backend protocols. The output documents pagination, mailbox selection, rendering options, config file handling, and backend selection. This matters because it establishes how the Himalaya tool queries and displays email headers, which is relevant for any integration or automation involving email retrieval.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help
- Tool: terminal, duration 259ms, status ok, no error
- Supported backends: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Default page size is 25 envelopes, configurable via envelope.list.page-size config key
- Options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account, --backend, --json, --log-level
- Config supports multiple TOML paths delimited by colon, env var HIMALAYA_CONFIG

## Concepts
- Himalaya CLI email client
- envelope list command
- IMAP/JMAP email backends
- TOML configuration

_Importance: 3 · Confidence: 1_
