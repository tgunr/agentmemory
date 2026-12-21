---
type: Error
title: himalaya thread command panics: server lacks UID THREAD support
description: IMAP server returns "Unknown command: UID THREAD", crashing email-lib
resource: agentmemory://observation/obs_mto7qvbu_853282b146ac
tags: ["IMAP", "UID THREAD", "server capability negotiation", "himalaya email CLI", "panic on unwrap", "email threading / 邮件线索", "IMAP protocol errors", "error"]
timestamp: 2026-09-05T10:01:37.046257+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 5
confidence: 1
---
# Summary

Attempting to fetch the message thread for message 112048 via himalaya caused an application panic because the IMAP server responded "Unknown command: UID THREAD", meaning it does not implement the THREAD capability. The error surfaced through email-lib 0.26.4's imap envelope threading module, which unwraps the response and crashes instead of degrading gracefully. This is important because threaded view commands cannot be used against this account without client-side threading fallback or server capability changes.

## Facts
- Command run: himalaya message thread --account default 112048 2>&1 | head -240
- himalaya application panicked: called Result::unwrap() on Err value ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Panic location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- IMAP server does not support the UID THREAD extension (RFC 5256-like threading), so the request fails with a Bad status response
- Preceding warnings: imap_codec::response rectified missing `text` to "..."; imap_client resolver received unsolicited Status with code Other("HIGHESTMODSEQ 15401163"); imap_client tasks::select reported missing required UNSEEN OK untagged response
- Command exit_code reported as 0 despite the panic (pipeline with head masks the failure status)
- email-lib version in cache path is 0.26.4

## Concepts
- IMAP
- UID THREAD
- server capability negotiation
- himalaya email CLI
- panic on unwrap
- email threading / 邮件线索
- IMAP protocol errors

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
