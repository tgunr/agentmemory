---
type: CommandRun
title: Listed recent email envelopes with Himalaya
description: Default account, page size 25; completed without errors
resource: agentmemory://observation/obs_my1qzpjt_44e9d883b222
tags: ["himalaya", "email", "envelope listing", "mailbox", "commandrun"]
timestamp: 2026-12-24T16:00:11.801306+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 3
confidence: 1
---
# Summary

The command queried the default mail account and returned a table of recent envelopes. It completed successfully in about 1.6 seconds. The visible results span IDs 370152 through 370169 and include transactional and promotional messages.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25
- Status ok, no error; duration 1589 ms
- Returned a table of recent email envelopes for the default account
- Visible envelope IDs range from 370152 to 370169
- Visible messages include USAA debit alerts, T-Mobile order/payment documents, and promotional emails

## Concepts
- himalaya
- email
- envelope listing
- mailbox

_Importance: 3 · Confidence: 1_
