---
type: Error
title: himalaya thread command panics: IMAP server lacks UID THREAD support
description: Thread resolution via email-lib 0.26.4 fails with "Unknown command: UID THREAD"
resource: agentmemory://observation/obs_mto7qtu9_2d5e41e16558
tags: ["himalaya CLI", "IMAP THREAD extension (RFC 5256)", "UID THREAD command", "Rust panic on unwrap", "email-lib crate", "IMAP capability missing / E-Mail-Threading", "error"]
timestamp: 2026-09-05T10:01:35.116290+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 6
confidence: 1
---
# Summary

Running `himalaya message thread --account default 112049` crashed the himalaya client while resolving the message thread. The IMAP server returned "Unknown command: UID THREAD", meaning the THREAD capability is unavailable, and email-lib 0.26.4 unwraps the error and panics instead of degrading gracefully. This indicates thread viewing is unusable against this IMAP account without server-side THREAD support or a fallback threading strategy.

## Facts
- Command: himalaya message thread --account default 112049 2>&1 | head -240 (timeout 180)
- Panic message: called `Result::unwrap()` on an `Err` value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Panic location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- The IMAP server responds Bad to the UID THREAD command, i.e. the IMAP THREAD extension (RFC 5256) is not supported/enabled on this account.
- Prior warnings in same run: imap_codec "Rectified missing `text` to \"...\""; unsolicited Status with HIGHESTMODSEQ 15401163; imap_client select task reported "missing required UNSEEN OK untagged response".
- Shell exit_code reported as 0 despite the application panic (output was piped through head).

## Concepts
- himalaya CLI
- IMAP THREAD extension (RFC 5256)
- UID THREAD command
- Rust panic on unwrap
- email-lib crate
- IMAP capability missing / E-Mail-Threading

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
