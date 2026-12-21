---
type: Error
title: himalaya message thread crashes on unsupported IMAP UID THREAD
description: email-lib 0.26.4 panics when IMAP server rejects UID THREAD command
resource: agentmemory://observation/obs_mto7qzqi_3685e99a30a7
tags: ["IMAP UID THREAD extension", "email-lib panic on Bad response", "himalaya email client", "error"]
timestamp: 2026-09-05T10:01:42.757227+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 5
confidence: 1
---
# Summary

The himalaya email client attempted to fetch message thread 112045 using the IMAP UID THREAD extension, but the server does not support this command and returned a BAD response. The email-lib library (v0.26.4) unwraps the error instead of handling it gracefully, causing a panic at imap.rs:138 in the thread module.

## Facts
- Command: himalaya message thread --account default 112045
- IMAP server returned BAD status: "Unknown command: UID THREAD"
- email-lib 0.26.4 calls Result::unwrap() on ThreadMessagesError causing application panic
- Crash location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- WARN logs: missing UNSEEN OK untagged response, rectified missing text, unsolicited HIGHESTMODSEQ status
- Exit code was 0 despite the crash/panic

## Concepts
- IMAP UID THREAD extension
- email-lib panic on Bad response
- himalaya email client

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
