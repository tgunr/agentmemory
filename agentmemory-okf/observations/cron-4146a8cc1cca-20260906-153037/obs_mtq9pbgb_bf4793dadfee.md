---
type: CommandRun
title: Himalaya CLI thread retrieval failure
description: Attempting to fetch email message thread 112090
resource: agentmemory://observation/obs_mtq9pbgb_bf4793dadfee
tags: ["IMAP protocol", "Rust panic", "UID THREAD command", "email-lib", "commandrun"]
timestamp: 2026-09-06T20:31:56.214107+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 5
confidence: 1
---
# Summary

The himalaya CLI tool crashed while attempting to retrieve a specific message thread via IMAP. The failure is due to an unhandled error where the IMAP server returned an unknown command "UID THREAD", causing an unwrap() panic in the email-lib dependency.

## Facts
- Command executed: himalaya message thread --account default --folder INBOX 112090
- Application panicked with ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Error message: "Unknown command: UID THREAD"
- Crash location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138

## Concepts
- IMAP protocol
- Rust panic
- UID THREAD command
- email-lib

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
