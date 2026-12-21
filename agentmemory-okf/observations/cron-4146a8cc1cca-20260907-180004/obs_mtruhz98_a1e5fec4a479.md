---
type: CommandRun
title: Himalaya thread command panics on unsupported UID THREAD
description: Himalaya message thread for account default, message/thread 112102
resource: agentmemory://observation/obs_mtruhz98_a1e5fec4a479
tags: ["Himalaya CLI", "IMAP thread retrieval", "UID THREAD", "email-lib 0.26.4", "Rust unwrap panic", "IMAP server compatibility", "commandrun"]
timestamp: 2026-09-07T23:01:51.925704+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 5
confidence: 1
---
# Summary

The Himalaya thread query for account default and thread/message 112102 failed inside email-lib 0.26.4 because the IMAP server returned “Unknown command: UID THREAD”, and the client panicked while unwrapping the error. The command still showed exit_code 0, probably because the shell pipeline’s last command, tail, succeeded. This makes thread retrieval unusable under that server/command path and may require an alternate thread listing or compatibility handling.

## Facts
- Command run: himalaya message thread --account default 112102 2>&1 | tail -n 120
- Tool reported exit_code 0 and error null despite a panic, likely because the pipeline’s final command tail exited 0.
- Output included an imap_codec warning about rectifying a missing text field and an unsolicited Status response with HIGHESTMODSEQ 15412067.
- The IMAP select path warned that a required UNSEEN OK untagged response was missing.
- The process panicked with Result::unwrap() on an Err value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") }))).
- Panic location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138

## Concepts
- Himalaya CLI
- IMAP thread retrieval
- UID THREAD
- email-lib 0.26.4
- Rust unwrap panic
- IMAP server compatibility

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
