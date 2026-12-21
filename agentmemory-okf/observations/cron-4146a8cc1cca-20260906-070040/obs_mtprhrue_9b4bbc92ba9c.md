---
type: Error
title: himalaya message thread panics: server lacks UID THREAD support
description: IMAP THREAD extension unsupported by account default server
resource: agentmemory://observation/obs_mtprhrue_9b4bbc92ba9c
tags: ["himalaya CLI", "IMAP THREAD extension", "UID THREAD unsupported", "email-lib panic", "IMAP unsolicited untagged response", "error handling", "error"]
timestamp: 2026-09-06T12:02:11.122111+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_070040
importance: 6
confidence: 1
---
# Summary

Running the thread view for message 112080 on the default himalaya account caused a crash because the connected IMAP server does not implement the THREAD extension, returning "Unknown command: UID THREAD". The email-lib crate unwraps the error instead of handling it gracefully, so any thread query on this account will panic. This matters for the app's thread feature: it must guard against servers lacking UID THREAD, and the exit code 0 masks the failure from callers.

## Facts
- Command run: himalaya message thread --account default 112080 (timeout 30)
- Process panicked at email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Panic message: called `Result::unwrap()` on `Err` value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Server returned StatusBody kind Bad, text "Unknown command: UID THREAD"
- Warnings before panic: imap_codec rectified missing `text` to "..."; imap_client received unsolicited Status untagged response with code Other(b"HIGHESTMODSEQ 15406204"); select task warned of missing required UNSEEN OK untagged response
- Command reported exit_code 0 despite the panic

## Concepts
- himalaya CLI
- IMAP THREAD extension
- UID THREAD unsupported
- email-lib panic
- IMAP unsolicited untagged response
- error handling

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
