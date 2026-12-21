---
type: Error
title: himalaya message thread crashes on unsupported UID THREAD IMAP command
description: post_tool_call terminal hook output
resource: agentmemory://observation/obs_mtrui5xe_1d42512cc7be
tags: ["IMAP UID THREAD command", "email-lib panic on Bad response", "himalaya email client", "error"]
timestamp: 2026-09-07T23:02:00.573775+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 5
confidence: 1
---
# Summary

The himalaya CLI crashed while fetching message thread 112095 because the IMAP server responded with "Unknown command: UID THREAD". The email-lib crate panicked via unwrap() instead of gracefully degrading when the THREAD extension is unavailable. This indicates the client assumes IMAP THREAD support that the server does not provide.

## Facts
- Executed: himalaya message thread --account default 112095 2&>1 | tail -n 120
- Application panicked: called Result::unwrap() on an Err value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Crash location: email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Root cause: IMAP server does not support the UID THREAD command (THREAD extension missing)
- Preceding warnings: missing UNSEEN OK untagged response, rectified missing text, unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP UID THREAD command
- email-lib panic on Bad response
- himalaya email client

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
