---
type: Error
title: himalaya message thread panics on unsupported UID THREAD command
description: IMAP server rejected UID THREAD, causing email-lib unwrap panic
resource: agentmemory://observation/obs_mtq5estt_60735c40c8e3
tags: ["IMAP UID THREAD command", "email threading", "himalaya email client", "email-lib IMAP thread module", "unsupported IMAP command handling", "error"]
timestamp: 2026-09-06T18:31:47.053908+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_133020
importance: 5
confidence: 1
---
# Summary

The himalaya email client attempted to retrieve a message thread (ID 112080) via IMAP. The server does not support the UID THREAD command, returning a Bad status response. The email-lib library (v0.26.4) unwrapped this error without handling it, causing a panic/crash in the IMAP thread module. Warnings about missing UNSEEN and malformed status text also appeared before the crash.

## Facts
- Command: himalaya message thread --account default 112080
- IMAP server responded: Unknown command: UID THREAD
- Panic at email-lib-0.26.4/src/email/envelope/thread/imap.rs:138 via Result::unwrap() on ThreadMessagesError
- Warnings: missing UNSEEN OK untagged response and rectified missing text in IMAP status response
- Exit code reported as 0 despite application panic

## Concepts
- IMAP UID THREAD command
- email threading
- himalaya email client
- email-lib IMAP thread module
- unsupported IMAP command handling

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
