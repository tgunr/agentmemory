---
type: Error
title: himalaya message thread panics: server lacks UID THREAD support
description: IMAP command UID THREAD rejected as unknown by mail server
resource: agentmemory://observation/obs_mtprhoxx_3385e6b31fd0
tags: ["himalaya email CLI", "IMAP UID THREAD extension unsupported", "email-lib Rust crate", "panic on Result::unwrap", "IMAP protocol warnings", "error"]
timestamp: 2026-09-06T12:02:07.360649+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_070040
importance: 5
confidence: 1
---
# Summary

The himalaya CLI's message thread subcommand crashed because the configured IMAP server does not support the UID THREAD extension, returning "Unknown command: UID THREAD". email-lib unwraps the resolve task result, turning the unsupported-command response into a panic rather than a graceful error. This means threading-related himalaya commands are unusable against this account and would need a fallback (e.g., client-side threading from References/In-Reply-To headers).

## Facts
- Command: himalaya message thread --account default 112081 (timeout 30)
- Application panicked: called `Result::unwrap()` on an `Err` value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(...)))
- Server responded: StatusBody { kind: Bad, text: "Unknown command: UID THREAD" }
- Panic location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Additional IMAP warnings: imap_codec rectified missing `text` to "..."; unsolicited Status HIGHESTMODSEQ 15406204; missing required UNSEEN OK untagged response in imap_client select task
- Reported exit_code was 0 despite the panic
- Cargo registry path prefix: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/

## Concepts
- himalaya email CLI
- IMAP UID THREAD extension unsupported
- email-lib Rust crate
- panic on Result::unwrap
- IMAP protocol warnings

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
