---
type: CommandRun
title: himalaya envelope list returns empty with IMAP warnings
description: Terminal command listing envelopes after 2026-09-11 via default account
resource: agentmemory://observation/obs_mtxuzdgm_43dc415cbeac
tags: ["himalaya email client", "IMAP protocol", "envelope list", "commandrun"]
timestamp: 2026-09-12T04:02:00.540490+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_230052
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya with the default account, filtering for messages after 2026-09-11. Across three retries, the command returned an empty array each time while emitting repeated IMAP protocol warnings about missing text fields, unsolicited status responses containing HIGHESTMODSEQ 15432163, and missing UNSEEN OK untagged responses during mailbox selection. The command completed with exit code 0 and no error despite the warnings.

## Facts
- Command loop ran 3 times with 2-second sleeps between attempts
- himalaya envelope list --account default -o json after 2026-09-11 returned empty JSON array [] each time
- IMAP warnings: missing text rectified to "...", unsolicited Status HIGHESTMODSEQ 15432163
- Missing required UNSEEN OK untagged response in select task
- Exit code 0, error null

## Concepts
- himalaya email client
- IMAP protocol
- envelope list

_Importance: 4 · Confidence: 1_
