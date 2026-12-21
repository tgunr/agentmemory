---
type: Error
title: Himalaya IMAP thread command panics on unsupported UID THREAD
description: himalaya message thread --account default 112099
resource: agentmemory://observation/obs_mtrwn34p_5e3d8a9a3f37
tags: ["IMAP UID THREAD extension", "Rust Result unwrap panic", "email-lib IMAP threading", "himalaya email client", "error"]
timestamp: 2026-09-08T00:01:49.460705+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 5
confidence: 1
---
# Summary

The himalaya email client attempted to fetch a message thread using the IMAP UID THREAD command, but the server responded with "Unknown command: UID THREAD". The code in email-lib 0.26.4 unwraped the result instead of handling the error gracefully, causing a panic/crash at imap.rs:138. This indicates the IMAP server does not support the THREAD extension and the client lacks fallback handling.

## Facts
- Command ran: himalaya message thread --account default 112099 (piped through sed)
- Application panicked with ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Panic location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138, caused by Result::unwrap() on an Err value
- IMAP server rejected the UID THREAD command as unknown
- Prior warnings: missing UNSEEN OK untagged response and rectified missing IMAP text fields
- Process exit code was 0 because sed succeeded after himalaya crashed

## Concepts
- IMAP UID THREAD extension
- Rust Result unwrap panic
- email-lib IMAP threading
- himalaya email client

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
