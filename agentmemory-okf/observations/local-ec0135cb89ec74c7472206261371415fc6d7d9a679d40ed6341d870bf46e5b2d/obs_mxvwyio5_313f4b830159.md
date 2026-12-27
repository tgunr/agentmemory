---
type: CommandRun
title: himalaya envelope list help output
description: Terminal command listing envelope list options and flags
resource: agentmemory://observation/obs_mxvwyio5_313f4b830159
tags: ["CLI help documentation", "email envelope listing", "himalaya email client", "commandrun"]
timestamp: 2026-12-20T14:00:36.867291+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 2
confidence: 1
---
# Summary

Ran himalaya envelope list --help to retrieve CLI documentation. The output describes listing envelopes for the active account with pagination, mailbox filtering, recipient/sender rendering, attachment flagging, JSON output, logging, and multi-backend support. This is reference information about the command's interface and options.

## Facts
- Command executed: himalaya envelope list --help
- Lists envelopes for active account, ordered by date descending (most recent first)
- Default page size is 25 when neither CLI flag nor config value is set
- Page numbering starts at 1; page 1 shows most recent envelopes
- Supported backend values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account, --backend, --json, --log-level, --log-file
- --recipient renders To: instead of From:, useful for sent folders
- --has-attachment populates ATT column and is opt-in due to potential extra backend lookup cost
- --json enables JSON output for data or errors
- --log-level overrides RUST_LOG; possible values: off, error, warn, info, debug, trace

## Concepts
- CLI help documentation
- email envelope listing
- himalaya email client

_Importance: 2 · Confidence: 1_
