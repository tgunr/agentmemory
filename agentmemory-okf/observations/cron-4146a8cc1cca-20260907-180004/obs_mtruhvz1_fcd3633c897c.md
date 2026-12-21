---
type: CommandRun
title: Himalaya message thread crash: "Unknown command: UID THREAD"
description: Ran himalaya message thread for account default, message/thread ID 112107; process panicked in email-lib but reported exit code 0
resource: agentmemory://observation/obs_mtruhvz1_fcd3633c897c
tags: ["IMAP UID THREAD", "himalaya CLI", "email-lib 0.26.4", "Rust panic unwrap", "imap_codec / imap_client", "thread retrieval", "commandrun"]
timestamp: 2026-09-07T23:01:47.674476+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 6
confidence: 1
---
# Summary

The himalaya CLI was asked to fetch a message thread for account default and thread/message ID 112107, but the IMAP backend rejected the UID THREAD command, causing email-lib to panic during unwrapping. This indicates an IMAP server extension compatibility problem between himalaya/email-lib 0.26.4 and the configured mail server, so thread retrieval failed even though the terminal reported success.

## Facts
- Command: himalaya message thread --account default 112107
- Panic: called Result::unwrap() on an Err value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Root cause appears to be the mail server/backend not supporting the IMAP UID THREAD command, which email-lib attempts to use for thread retrieval
- imap_client logged unsolicited status HIGHESTMODSEQ 15412067 and warnings about missing text and missing required UNSEEN OK untagged response
- Panic location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Shell reported exit_code 0 despite the Rust application panicking

## Concepts
- IMAP UID THREAD
- himalaya CLI
- email-lib 0.26.4
- Rust panic unwrap
- imap_codec / imap_client
- thread retrieval

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
