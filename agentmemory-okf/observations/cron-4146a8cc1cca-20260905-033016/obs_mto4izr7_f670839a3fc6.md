---
type: CommandRun
title: Himalaya envelope list returned empty results with IMAP warnings
description: Ran himalaya envelope list --account default date 2026-09-04
resource: agentmemory://observation/obs_mto4izr7_f670839a3fc6
tags: ["himalaya CLI", "IMAP email client", "envelope listing", "commandrun"]
timestamp: 2026-09-05T08:31:30.687530+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_033016
importance: 3
confidence: 1
---
# Summary

The himalaya CLI listed email envelopes for the default account on 2026-09-04. The command completed successfully with exit code 0 but returned an empty table, indicating no emails matched the date filter. Several IMAP protocol warnings about malformed server responses were emitted but did not prevent completion.

## Facts
- Command: himalaya envelope list --account default date 2026-09-04
- Exit code: 0, error: null
- IMAP warnings logged: missing `text` field rectified to "...", unsolicited Status HIGHESTMODSEQ 15399746, missing UNSEEN OK untagged response
- Result table was empty — no email envelopes found for 2026-09-04

## Concepts
- himalaya CLI
- IMAP email client
- envelope listing

_Importance: 3 · Confidence: 1_
