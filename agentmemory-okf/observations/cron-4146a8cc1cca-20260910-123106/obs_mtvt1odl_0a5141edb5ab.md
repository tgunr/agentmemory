---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtvt1odl_0a5141edb5ab
tags: ["IMAP protocol", "untagged response", "HIGHESTMODSEQ", "himalaya client", "commandrun"]
timestamp: 2026-09-10T17:32:16.386707+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_123106
importance: 2
confidence: 1
---
# Summary

The user listed the 5 most recent envelopes in the default Himalaya account. The command output included IMAP client warnings regarding untagged responses and HIGHESTMODSEQ, but successfully displayed the envelope table.

## Facts
- Command: himalaya envelope list --account default -s 5
- IMAP client warning: received unsolicited HIGHESTMODSEQ response
- IMAP client warning: missing required UNSEEN OK untagged response
- Found 5 recent envelopes with various subjects from Nextdoor, Quora, and xTool

## Concepts
- IMAP protocol
- untagged response
- HIGHESTMODSEQ
- himalaya client

_Importance: 2 · Confidence: 1_
