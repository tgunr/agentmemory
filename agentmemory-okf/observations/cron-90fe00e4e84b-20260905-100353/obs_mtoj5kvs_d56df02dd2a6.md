---
type: CommandRun
title: Himalaya template send fails: IMAP folder not found
description: Post-fix test of himalaya template send to davec@polymicro.net
resource: agentmemory://observation/obs_mtoj5kvs_d56df02dd2a6
tags: ["himalaya CLI", "IMAP", "template send", "missing mailbox or folder", "IMAP BINARY extension fallback", "commandrun"]
timestamp: 2026-09-05T15:20:59.116272+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A himalaya template send test was run after a folder fix using a temporary EML file. It failed because the IMAP server returned NO for a nonexistent folder, after falling back from the BINARY extension. The test did not send successfully.

## Facts
- Created /tmp/him-tmpl2.eml with From backup-check@hermes, To davec@polymicro.net, Subject hermes template test 10:26 (post-fix), and body himalaya template send after folder fix.
- Ran himalaya template send with the message as stdin; the himalaya command returned rc=1, while the overall terminal command exited 0 because the final echo reported rc.
- IMAP client logged: IMAP BINARY extension not supported, using fallback.
- Error chain: cannot add IMAP message; cannot resolve IMAP task; unexpected NO response: Folder doesn't exist. (Failure).
- The failure indicates the targeted IMAP folder does not exist or is not accessible for the send operation.

## Concepts
- himalaya CLI
- IMAP
- template send
- missing mailbox or folder
- IMAP BINARY extension fallback

## Files
- `/tmp/him-tmpl2.eml`

_Importance: 5 · Confidence: 1_
