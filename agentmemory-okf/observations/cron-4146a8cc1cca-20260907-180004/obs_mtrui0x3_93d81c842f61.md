---
type: CommandRun
title: Himalaya thread command panics on unsupported UID THREAD
description: Running himalaya message thread --account default 112101 crashed the IMAP client.
resource: agentmemory://observation/obs_mtrui0x3_93d81c842f61
tags: ["Himalaya email CLI", "IMAP UID THREAD", "email-lib", "Rust panic unwrap", "commandrun"]
timestamp: 2026-09-07T23:01:54.084225+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 5
confidence: 1
---
# Summary

Running himalaya message thread for account default and thread/message 112101 triggered an IMAP client panic because the server rejected UID THREAD as an unknown command. The panic occurred in email-lib 0.26.4 at thread/imap.rs:138 during unwrapping of ThreadMessagesError. The command still reported exit code 0, which may hide the failure in automation.

## Facts
- Command: himalaya message thread --account default 112101
- The IMAP server returned Bad response "Unknown command: UID THREAD"
- email-lib 0.26.4 panicked at /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138 while unwrapping ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Logs included HIGHESTMODSEQ 15412067 and warnings about missing text and missing required UNSEEN OK untagged response
- The terminal command reported exit_code 0 even though the application panicked

## Concepts
- Himalaya email CLI
- IMAP UID THREAD
- email-lib
- Rust panic unwrap

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
