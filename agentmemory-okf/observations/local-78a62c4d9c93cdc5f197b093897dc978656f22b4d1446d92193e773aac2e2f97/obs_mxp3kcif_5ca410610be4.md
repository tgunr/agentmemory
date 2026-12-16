---
type: CommandRun
title: Discover Himalaya CLI envelope list options
description: Running help command for himalaya envelope list
resource: agentmemory://observation/obs_mxp3kcif_5ca410610be4
tags: ["CLI help", "email envelopes", "himalaya CLI", "backend protocols", "commandrun"]
timestamp: 2026-12-15T19:31:09.783900+00:00
source: agentmemory
session_id: local-78a62c4d9c93cdc5f197b093897dc978656f22b4d1446d92193e773aac2e2f97
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope list' tool to understand its usage and available options. This provides insight into how to list, filter, and paginate email envelopes across different backends using the Himalaya CLI.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Envelopes are ordered by date descending by default
- Supports filtering via 'envelope search' with a shared DSL
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Configurable via HIMALAYA_CONFIG environment variable
- Output can be formatted as JSON using the --json flag

## Concepts
- CLI help
- email envelopes
- himalaya CLI
- backend protocols

_Importance: 2 · Confidence: 1_
