---
type: Error
title: himalaya panics when server lacks UID THREAD IMAP extension
description: Running `himalaya message thread --account default 112101`
resource: agentmemory://observation/obs_mtrwn1fn_06905edc9af5
tags: ["IMAP UID THREAD extension", "himalaya email client", "email-lib IMAP thread resolution", "Rust panic unwrap on Err", "error"]
timestamp: 2026-09-08T00:01:47.262290+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 5
confidence: 1
---
# Summary

The himalaya email client crashed with a panic while listing a message thread because the IMAP server does not support the UID THREAD extension and returned "Unknown command: UID THREAD". The code in email-lib 0.26.4 unwraps a Result without handling this Bad response, causing the crash. Warnings about missing UNSEEN OK responses preceded the failure.

## Facts
- Command: himalaya message thread --account default 112101
- IMAP server responded "Unknown command: UID THREAD" (Bad status)
- Panic at email-lib 0.26.4: imap.rs:138, unwrap() on ThreadMessagesError
- Error type: ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, text: "Unknown command: UID THREAD" }))
- Prior warnings: missing UNSEEN OK untagged response on select; rectified missing IMAP text
- Exit code 0 despite application panic/crash

## Concepts
- IMAP UID THREAD extension
- himalaya email client
- email-lib IMAP thread resolution
- Rust panic unwrap on Err

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138`

_Importance: 5 · Confidence: 1_
