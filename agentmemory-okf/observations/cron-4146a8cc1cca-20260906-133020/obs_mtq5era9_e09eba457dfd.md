---
type: Error
title: himalaya thread command panics: server lacks UID THREAD
description: Fetching thread for message 112077 failed with IMAP status Bad "Unknown command: UID THREAD"
resource: agentmemory://observation/obs_mtq5era9_e09eba457dfd
tags: ["himalaya CLI", "IMAP UID THREAD extension", "email threading", "Rust panic on unwrap", "client-side thread resolution via References/In-Reply-To", "email-lib 0.26.4", "IMAP SELECT response parsing", "error"]
timestamp: 2026-09-06T18:31:45.054001+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_133020
importance: 6
confidence: 1
---
# Summary

Running `himalaya message thread --account default 112077` crashed because the default IMAP account's server does not implement the UID THREAD extension, returning "Unknown command: UID THREAD". The email-lib 0.26.4 code at thread/imap.rs:138 unwraps the error rather than falling back to client-side thread reconstruction from References/In-Reply-To headers. Additional warnings about HIGHESTMODSEQ and a missing UNSEEN untagged response suggest the server is also nonstandard in its SELECT responses.

## Facts
- Command run: himalaya message thread --account default 112077 (timeout 120)
- Exit code reported as 0 despite the process panicking
- Panic message: called `Result::unwrap()` on an `Err` value: ThreadMessagesError(ResolveTask(UnexpectedBadResponse(StatusBody { kind: Bad, code: None, text: Text("Unknown command: UID THREAD") })))
- Panic location: /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Server rejected the IMAP UID THREAD extension, meaning threading must be resolved client-side (e.g. via References/In-Reply-To headers) instead of relying on server-side THREAD
- Preceding IMAP warnings: missing text rectified to "...", unsolicited Status Ok with HIGHESTMODSEQ 15407848, and "missing required UNSEEN OK untagged response" during SELECT
- Library email-lib 0.26.4 does not gracefully handle a server without UID THREAD; it unwraps the error and panics

## Concepts
- himalaya CLI
- IMAP UID THREAD extension
- email threading
- Rust panic on unwrap
- client-side thread resolution via References/In-Reply-To
- email-lib 0.26.4
- IMAP SELECT response parsing

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 6 · Confidence: 1_
