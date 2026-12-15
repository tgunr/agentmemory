---
type: CommandRun
title: Himalaya CLI crash on thread retrieval
description: Attempted to fetch email thread 112092 via himalaya
resource: agentmemory://observation/obs_mtq9p9rq_bb300c2bfcd1
tags: ["IMAP protocol", "UID THREAD command", "Rust panic", "email-lib", "commandrun"]
timestamp: 2026-09-06T20:31:54.032053+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 6
confidence: 1
---
# Summary

The attempt to retrieve a specific email thread using the Himalaya CLI failed because the underlying email library issued a 'UID THREAD' command that the IMAP server does not recognize. This caused an unhandled Result::unwrap() panic in the email-lib crate.

## Facts
- Command: himalaya message thread --account default --folder INBOX 112092
- Error: The application panicked with ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Root cause: The IMAP server returned "Unknown command: UID THREAD"
- Location of error in source: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138

## Concepts
- IMAP protocol
- UID THREAD command
- Rust panic
- email-lib

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
