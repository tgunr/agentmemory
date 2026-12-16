---
type: CommandRun
title: Himalaya CLI error: UID THREAD command failure
description: Attempted to fetch message thread 112080 via himalaya
resource: agentmemory://observation/obs_mtq9pegr_8bad745efdf1
tags: ["IMAP protocol", "UID THREAD command", "Rust panic", "imap_codec", "thread resolution", "commandrun"]
timestamp: 2026-09-06T20:32:00.119448+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 5
confidence: 1
---
# Summary

The `himalaya` CLI tool crashed when attempting to retrieve a message thread because the underlying IMAP server does not support the `UID THREAD` command. This indicates a compatibility issue between the `email-lib` implementation of thread resolution and the specific IMAP server being queried.

## Facts
- Command: TZ=UTC; himalaya message thread --account default --folder INBOX 112080
- The application panicked due to an unhandled `Result::unwrap()` on an `Err` value
- Error type: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Root cause: IMAP server returned "Unknown command: UID THREAD"
- Crash location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138

## Concepts
- IMAP protocol
- UID THREAD command
- Rust panic
- imap_codec
- thread resolution

_Importance: 5 · Confidence: 1_
