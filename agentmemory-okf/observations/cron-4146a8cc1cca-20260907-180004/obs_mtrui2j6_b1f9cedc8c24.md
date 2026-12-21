---
type: CommandRun
title: Himalaya thread fetch panics on UID THREAD
description: himalaya message thread --account default 112099 failed in email-lib
resource: agentmemory://observation/obs_mtrui2j6_b1f9cedc8c24
tags: ["Himalaya CLI", "IMAP UID THREAD", "email-lib", "Rust Result unwrap panic", "IMAP envelope thread fetch", "commandrun"]
timestamp: 2026-09-07T23:01:56.172751+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 4
confidence: 1
---
# Summary

A Himalaya message-thread lookup for account default and thread 112099 crashed inside email-lib 0.26.4 because the IMAP server returned an unknown command for UID THREAD. The unwrap on the thread-message resolution result triggered the panic, while the shell still reported exit code 0. This indicates an IMAP command compatibility or protocol-response parsing issue in the email library path.

## Facts
- Command: himalaya message thread --account default 112099, piped to tail -n 120.
- The process reported exit code 0, but output contained an application panic/crash.
- Panic message: called Result::unwrap() on an Err value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") }))).
- Failure location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138.
- IMAP warnings included missing text, unsolicited HIGHESTMODSEQ 15412067, and missing required UNSEEN OK untagged response.

## Concepts
- Himalaya CLI
- IMAP UID THREAD
- email-lib
- Rust Result unwrap panic
- IMAP envelope thread fetch

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 4 · Confidence: 1_
