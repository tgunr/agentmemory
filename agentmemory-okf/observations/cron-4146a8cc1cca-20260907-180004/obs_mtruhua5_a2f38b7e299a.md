---
type: Error
title: himalaya IMAP thread command panics on unsupported UID THREAD
description: himalaya message thread --account default 112108
resource: agentmemory://observation/obs_mtruhua5_a2f38b7e299a
tags: ["IMAP UID THREAD command", "email thread resolution panic", "IMAP server capability mismatch", "メールスレッド取得エラー", "error"]
timestamp: 2026-09-07T23:01:45.482422+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 6
confidence: 1
---
# Summary

The himalaya email client crashed while attempting to list a message thread via IMAP. The server does not support the UID THREAD command, causing an unwrap() panic in email-lib 0.26.4's IMAP thread resolution code. This indicates the client lacks graceful handling for IMAP servers that do not implement THREAD extensions.

## Facts
- Command: himalaya message thread --account default 112108
- Application panicked with ThreadMessagesError at email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Root cause: IMAP server returned BAD response "Unknown command: UID THREAD"
- WARN logs: missing text rectified, unsolicited HIGHESTMODSEQ status, missing UNSEEN OK untagged response
- Panic message: called Result::unwrap() on an Err value

## Concepts
- IMAP UID THREAD command
- email thread resolution panic
- IMAP server capability mismatch
- メールスレッド取得エラー

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138`

_Importance: 6 · Confidence: 1_
