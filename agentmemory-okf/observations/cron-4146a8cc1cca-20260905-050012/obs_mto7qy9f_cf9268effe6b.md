---
type: CommandRun
title: himalaya message thread crashes due to unsupported IMAP UID THREAD
description: Terminal command execution showing email-lib panic
resource: agentmemory://observation/obs_mto7qy9f_cf9268effe6b
tags: ["IMAP UID THREAD extension", "email-lib panic handling", "IMAP capability negotiation", "commandrun"]
timestamp: 2026-09-05T10:01:40.847488+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 5
confidence: 1
---
# Summary

The himalaya CLI attempted to retrieve a message thread via IMAP, but the server does not support the UID THREAD extension. email-lib's thread module unwraps the result without handling the Bad response, causing a crash at imap.rs:138. This reveals a missing error-handling path for servers lacking THREAD capability.

## Facts
- Command: himalaya message thread --account default 112046
- Application panicked with ThreadMessagesError at email-lib-0.26.4/src/email/envelope/thread/imap.rs:138
- Root cause: IMAP server returned "Unknown command: UID THREAD" (Bad response)
- Panic occurred at Result::unwrap() on an Err value
- Preceding WARN logs about missing UNSEEN OK untagged response and rectified missing text

## Concepts
- IMAP UID THREAD extension
- email-lib panic handling
- IMAP capability negotiation

## Files
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/email-lib-0.26.4/src/email/envelope/thread/imap.rs`

_Importance: 5 · Confidence: 1_
