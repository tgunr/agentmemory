---
type: Search
title: Found Gmail app password in multiple cron report files
description: search_files for pattern ogzvkjjlculzmlcv under /Users/davec returned 30 matches across 5 markdown files
resource: agentmemory://observation/obs_mx7fxzko_abc8a23bb5b9
tags: ["Gmail app password", "credential exposure", "himalaya config", "secret scanning", "search"]
timestamp: 2026-12-03T10:57:50.424720+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 6
confidence: 1
---
# Summary

A file search for the Gmail app password pattern found 30 matches in 5 cron-report markdown files. The credential is hardcoded as auth.cmd in himalaya config examples for Gmail SMTP and IMAP backends. This reveals a secret embedded in local notes that may warrant rotation or removal from version control.

## Facts
- Tool: search_files, path: /Users/davec, pattern matched 30 times across 5 files
- Pattern is a 16-character Gmail app password used as auth.cmd = echo '...' in himalaya config
- Matched files are hermes__cron_*.md bundles dated 2026-08-27 to 2026-08-28 under /Users/davec/data/consolidated-okf/bundle/
- Password is referenced for both SMTP (send) and proposed IMAP (read) backends in himalaya config.toml
- One file notes the secret is already visible in local config and acceptable to reference in a user-delivered cron report
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15; call succeeded (is_error: false)

## Concepts
- Gmail app password
- credential exposure
- himalaya config
- secret scanning

## Files
- `/Users/davec/data/consolidated-okf/bundle/hermes__cron_4146a8cc1cca_20260828_063047.md`
- `/Users/davec/data/consolidated-okf/bundle/hermes__cron_4146a8cc1cca_20260828_060046.md`
- `/Users/davec/data/consolidated-okf/bundle/hermes__cron_4146a8cc1cca_20260828_053045.md`
- `/Users/davec/data/consolidated-okf/bundle/hermes__cron_4146a8cc1cca_20260827_070026.md`
- `/Users/davec/data/consolidated-okf/bundle/hermes__cron_4146a8cc1cca_20260828_103007.md`

_Importance: 6 · Confidence: 1_
