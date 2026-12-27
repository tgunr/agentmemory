---
type: CommandRun
title: himalaya envelope list --help displayed
description: Terminal command to view Himalaya CLI email client envelope list options
resource: agentmemory://observation/obs_mxua16gc_216d1fe2d338
tags: ["himalaya CLI email client", "envelope list command", "command-line help", "commandrun"]
timestamp: 2026-12-19T10:31:03.660863+00:00
source: agentmemory
session_id: local-9c1f182b0ecd67359b627a3631fda2d02eaf5c26648a9a24ae83117931472d8b
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to display the help for `himalaya envelope list`, revealing the CLI options for listing email envelopes in the Himalaya email client. The command succeeded, showing options for mailbox selection, pagination, table width, recipient rendering, attachment detection, and config file path. This helps understand the envelope listing interface for the email backend.

## Facts
- Command: export PATH=/opt/homebrew/bin:$PATH; himalaya envelope list --help 2>&1 | head -40
- Exit code: 0, status: ok, duration: 164ms
- Tool: terminal, tool_call_id: call_238ce55c9318cd1abdfc0a32
- Task ID: cron:4146a8cc1cca:932a325799194e3cbbe8400e9760f7af
- Options shown: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config
- Envelopes ordered by date descending; default page-size fallback is 25

## Concepts
- himalaya CLI email client
- envelope list command
- command-line help

_Importance: 2 · Confidence: 1_
