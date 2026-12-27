---
type: CommandRun
title: himalaya envelope list --help
description: Looked up help for listing email envelopes
resource: agentmemory://observation/obs_mx7fvhfw_1287b518ecdf
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-03T10:55:53.612785+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 1
confidence: 1
---
# Summary

Ran himalaya envelope list --help to inspect available options for listing email envelopes. The command supports mailbox selection, pagination, recipient rendering, attachment flag, config/account overrides, and backend selection. No errors occurred.

## Facts
- Command: himalaya envelope list [OPTIONS]
- Lists envelopes for the active account, ordered by date descending (most recent first)
- Options include -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account, -b/--backend
- Default page size fallback is 25 when not configured
- Exit code 0, no errors

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 1 · Confidence: 1_
