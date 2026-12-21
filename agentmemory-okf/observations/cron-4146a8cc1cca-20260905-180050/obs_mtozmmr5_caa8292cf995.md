---
type: CommandRun
title: Himalaya thread command crashed on unsupported UID THREAD
description: Running himalaya message thread --account default 112053 failed with an IMAP command error
resource: agentmemory://observation/obs_mtozmmr5_caa8292cf995
tags: ["Himalaya email CLI", "IMAP UID THREAD command", "Rust panic handling", "email-lib", "commandrun"]
timestamp: 2026-09-05T23:02:08.555339+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 4
confidence: 1
---
# Summary

The Himalaya message-thread command for account default and thread 112053 crashed while resolving thread messages. The server rejected the UID THREAD command with "Unknown command: UID THREAD", causing an unwrap panic in email-lib. This likely prevents thread retrieval for that mailbox/account and may require a server-compatible alternative or client fix.

## Facts
- Command: himalaya message thread --account default 112053
- The process panicked with ThreadMessagesError(ResolveTask(UnexpectedBadResponse(... text: "Unknown command: UID THREAD"))).
- Panic location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138, in Result::unwrap() on an Err value.
- IMAP warnings included HIGHESTMODSEQ 15404655 and a missing UNSEEN OK untagged response.
- The terminal reported exit_code 0 despite the application panic.

## Concepts
- Himalaya email CLI
- IMAP UID THREAD command
- Rust panic handling
- email-lib

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 4 · Confidence: 1_
