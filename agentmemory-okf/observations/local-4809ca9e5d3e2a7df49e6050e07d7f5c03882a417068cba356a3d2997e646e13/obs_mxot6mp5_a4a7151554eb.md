---
type: CommandRun
title: Check himalaya envelope list help
description: Exploring CLI options for the himalaya mail client
resource: agentmemory://observation/obs_mxot6mp5_a4a7151554eb
tags: ["CLI help documentation", "email envelope management", "himalaya mail client", "JSON output", "commandrun"]
timestamp: 2026-12-15T14:40:33.641337+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the himalaya CLI to understand how to list email envelopes. This provides information on mailbox filtering, pagination, backend selection, and output formatting.

## Facts
- The command used was `/opt/homebrew/bin/himalaya envelope list --help`
- The `envelope list` command supports mailbox selection via `-m/--mailbox`
- Pagination is supported via `-p/--page` and `-s/--page-size`
- The `--backend` option allows forcing specific protocols (imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp)
- The command can output in JSON format using the `--json` flag

## Concepts
- CLI help documentation
- email envelope management
- himalaya mail client
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
