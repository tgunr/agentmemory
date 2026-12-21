---
type: CommandRun
title: himalaya message thread command panicked on UID THREAD
description: Ran against default account for message 112072
resource: agentmemory://observation/obs_mtozmhof_caa0a80fc395
tags: ["IMAP UID THREAD command", "email threading", "panic / unwrap on Err", "himalaya email client", "commandrun"]
timestamp: 2026-09-05T23:02:01.976381+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 5
confidence: 1
---
# Summary

The himalaya CLI was asked to retrieve a message thread via IMAP. The email-lib threading module issued a UID THREAD command, which the IMAP server rejected as unknown, causing an unwrap() panic in the IMAP thread implementation at email-lib 0.26.4. This indicates the target IMAP server lacks THREAD extension support, which the client does not handle gracefully.

## Facts
- Command: himalaya message thread --account default 112072
- Application panicked: called Result::unwrap() on an Err value
- Error: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, text: "Unknown command: UID THREAD" })))
- Panic location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- IMAP server does not support the UID THREAD command
- Warnings: missing required UNSEEN OK untagged response; rectified missing text
- Exit code was 0 despite the panic/crash

## Concepts
- IMAP UID THREAD command
- email threading
- panic / unwrap on Err
- himalaya email client

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
