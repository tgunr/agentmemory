---
type: Error
title: himalaya `message thread` panics: server lacks UID THREAD support
description: Attempt to fetch thread for message 112047 on account default crashed the app
resource: agentmemory://observation/obs_mto6ozrv_d55429b8964b
tags: ["himalaya CLI", "IMAP THREAD extension", "UID THREAD command", "email-lib panic", "IMAP server capabilities", "thread resolution", "error"]
timestamp: 2026-09-05T09:32:09.878952+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_043029
importance: 6
confidence: 1
---
# Summary

Running himalaya's `message thread` command for message 112047 on the default account caused a panic. The IMAP server rejected the `UID THREAD` command as unknown, meaning the server does not advertise the THREAD capability, and email-lib 0.26.4 unwraps the error instead of handling it gracefully. Related IMAP warnings about missing UNSEEN and unsolicited HIGHESTMODSEQ responses suggest a somewhat non-compliant or minimal server implementation; threading features will not work against it.

## Facts
- Command run: `himalaya message thread --account default 112047`
- Exit code reported as 0 despite panic output
- Panic message: called `Result::unwrap()` on an `Err` value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Panic location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Additional IMAP warnings: imap_codec Rectified missing `text`; unsolicited Status(Ok, HIGHESTMODSEQ 15401157); imap_client missing required UNSEEN OK untagged response during SELECT
- Root cause: the IMAP server does not support the IMAP THREAD extension (UID THREAD command returned BAD)
- Library version involved: email-lib 0.26.4

## Concepts
- himalaya CLI
- IMAP THREAD extension
- UID THREAD command
- email-lib panic
- IMAP server capabilities
- thread resolution

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
