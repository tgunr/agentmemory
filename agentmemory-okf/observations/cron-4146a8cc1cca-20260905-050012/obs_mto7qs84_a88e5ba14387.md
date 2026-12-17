---
type: CommandRun
title: Himalaya message thread command failed
description: Terminal command execution for imap message threading
resource: agentmemory://observation/obs_mto7qs84_a88e5ba14387
tags: ["IMAP extension", "UID THREAD command", "Rust panic", "imap_client", "email-lib", "commandrun"]
timestamp: 2026-09-05T10:01:33.023535+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 6
confidence: 1
---
# Summary

The himalaya CLI tool crashed while attempting to fetch a message thread. The crash was caused by the underlying email library attempting to use the 'UID THREAD' IMAP command, which the current IMAP server does not support.

## Facts
- Command executed: himalaya message thread --account default 112050
- Application panicked due to `Result::unwrap()` on an `Err` value
- Error type: ThreadMessagesError(ResolveTask(UnexpectedBadResponse))
- Root cause: The IMAP server returned "Unknown command: UID THREAD"
- Error location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138

## Concepts
- IMAP extension
- UID THREAD command
- Rust panic
- imap_client
- email-lib

## Files
- `email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
