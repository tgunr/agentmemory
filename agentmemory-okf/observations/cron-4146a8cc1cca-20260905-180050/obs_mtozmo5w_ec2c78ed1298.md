---
type: CommandRun
title: Himalaya thread fetch crashed: Unknown command: UID THREAD
description: Ran himalaya message thread --account default 112045
resource: agentmemory://observation/obs_mtozmo5w_ec2c78ed1298
tags: ["Himalaya email client", "IMAP UID THREAD command", "email-lib-0.26.4", "Rust unwrap panic", "IMAP HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-05T23:02:10.385300+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 6
confidence: 1
---
# Summary

Fetching message thread 112045 with the Himalaya email client caused an IMAP server/client incompatibility: the server returned "Unknown command: UID THREAD". The email-lib-0.26.4 unwrap then panicked, so thread retrieval failed despite a zero exit code.

## Facts
- Command: himalaya message thread --account default 112045; reported exit_code 0 but the application panicked.
- IMAP logs showed a warning for HIGHESTMODSEQ 15404655 and missing required UNSEEN and text untagged responses.
- Panic: called Result::unwrap() on an Err value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") }))).
- Failure location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138

## Concepts
- Himalaya email client
- IMAP UID THREAD command
- email-lib-0.26.4
- Rust unwrap panic
- IMAP HIGHESTMODSEQ

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
