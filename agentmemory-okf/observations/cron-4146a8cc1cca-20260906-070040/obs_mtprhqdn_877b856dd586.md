---
type: Error
title: himalaya message thread panics: server lacks UID THREAD support
description: IMAP THREAD command fails with "Unknown command" and unwraps to panic
resource: agentmemory://observation/obs_mtprhqdn_877b856dd586
tags: ["IMAP THREAD", "himalaya CLI", "email-lib", "IMAP capability negotiation", "email threading", "Rust panic", "IMAP 邮件会话线索", "error"]
timestamp: 2026-09-06T12:02:09.221572+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_070040
importance: 5
confidence: 1
---
# Summary

Running `himalaya message thread`, the IMAP client issued `UID THREAD`, which the mail server rejected as an unknown command (no THREAD capability). email-lib 0.26.4 then unwrapped the error and panicked at `email/envelope/thread/imap.rs:138`. This blocks the thread view for the default account and indicates thread grouping needs a fallback that does not rely on IMAP THREAD.

## Facts
- Command: himalaya message thread --account default 112077 (timeout 30)
- himalaya panicked: called `Result::unwrap()` on Err value ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Panic location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138, inside Homebrew cargo cache registry src
- Server responded to UID THREAD with a BAD status: "Unknown command: UID THREAD", meaning the IMAP server does not advertise/support the THREAD capability
- Additional WARN logs: imap_codec rectified missing `text`; imap_client resolver received unsolicited Status OK untagged with HIGHESTMODSEQ 15406204; imap_client select task reported "missing required UNSEEN OK untagged response"
- Reported exit_code is 0 despite the panic (output captured, error null)

## Concepts
- IMAP THREAD
- himalaya CLI
- email-lib
- IMAP capability negotiation
- email threading
- Rust panic
- IMAP 邮件会话线索

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
