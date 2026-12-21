---
type: CommandRun
title: Himalaya thread command failed on unsupported UID THREAD
description: Running himalaya message thread for account default, message 112108, triggered an IMAP client panic.
resource: agentmemory://observation/obs_mtrwn4lt_ca54b9456527
tags: ["himalaya CLI", "IMAP", "UID THREAD", "email-lib 0.26.4", "Rust panic", "commandrun"]
timestamp: 2026-09-08T00:01:51.373935+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 4
confidence: 1
---
# Summary

The user ran a himalaya message thread command and the client crashed while resolving the thread over IMAP. The server rejected the UID THREAD command with Unknown command, so the email library unwrapped an error and panicked. This indicates the mail server or IMAP backend does not support the expected thread retrieval command.

## Facts
- The command attempted to fetch the thread for message/thread 112108 on the default himalaya account and piped output through sed.
- The process panicked with ThreadMessagesError(ResolveTask(UnexpectedBadResponse(... text: Unknown command: UID THREAD))).
- The panic came from Result::unwrap() on an Err value in email-lib 0.26.4 at /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs:138.
- IMAP warnings showed HIGHESTMODSEQ 15412093 and a missing required UNSEEN OK untagged response before the failure.
- The shell reported exit code 0 because the pipeline's final sed command succeeded, masking the underlying himalaya crash.

## Concepts
- himalaya CLI
- IMAP
- UID THREAD
- email-lib 0.26.4
- Rust panic

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 4 · Confidence: 1_
