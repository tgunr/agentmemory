---
type: CommandRun
title: himalaya message thread crashes due to unsupported IMAP UID THREAD
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mto7qwoy_a99973b3f4a0
tags: ["IMAP UID THREAD command", "email-lib crate", "Rust panic/unwrap error handling", "commandrun"]
timestamp: 2026-09-05T10:01:38.814723+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 5
confidence: 1
---
# Summary

The himalaya CLI attempted to fetch a message thread using the IMAP UID THREAD command, but the server does not support that extension and returned "Unknown command: UID THREAD". The email-lib library (v0.26.4) panicked at thread/imap.rs:138 because it called unwrap() on the error instead of handling the unsupported command gracefully, crashing the application.

## Facts
- Command: himalaya message thread --account default 112047
- IMAP server responded "Unknown command: UID THREAD", indicating the UID THREAD extension is not supported
- Application panicked at email-lib-0.26.4/src/email/envelope/thread/imap.rs:138 calling unwrap() on an Err value
- Error: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, text: "Unknown command: UID THREAD" })))
- Prior warnings: missing UNSEEN OK untagged response and rectified missing text in IMAP responses

## Concepts
- IMAP UID THREAD command
- email-lib crate
- Rust panic/unwrap error handling

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
