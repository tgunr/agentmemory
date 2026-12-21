---
type: Error
title: himalaya email client panics on IMAP UID THREAD command
description: Running `himalaya message thread --account default 112071`
resource: agentmemory://observation/obs_mtozmjee_824474de538d
tags: ["IMAP UID THREAD extension", "email client panic", "himalaya", "email-lib", "error"]
timestamp: 2026-09-05T23:02:04.209907+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 6
confidence: 1
---
# Summary

The himalaya email client crashed while threading message 112071 because the IMAP server does not support the UID THREAD extension. The code in email-lib unwraps a Result without handling the Bad response, causing a panic. Several IMAP protocol warnings preceded the crash, indicating the server sent non-standard or missing untagged responses.

## Facts
- Command: himalaya message thread --account default 112071
- IMAP server responded: Unknown command: UID THREAD
- Application panicked at Result::unwrap() on ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Panic location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Preceding warnings: missing text rectified, unsolicited HIGHESTMODSEQ status, missing UNSEEN OK untagged response
- Exit code reported: 0

## Concepts
- IMAP UID THREAD extension
- email client panic
- himalaya
- email-lib

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
