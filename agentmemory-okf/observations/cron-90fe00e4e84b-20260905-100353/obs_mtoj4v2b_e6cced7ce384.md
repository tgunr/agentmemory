---
type: CommandRun
title: Himalaya test email send crashed in mail-parser
description: A direct himalaya message send test failed with a Rust parser panic.
resource: agentmemory://observation/obs_mtoj4v2b_e6cced7ce384
tags: ["Himalaya CLI", "mail-parser", "Rust panic", "email parsing", "CLI email send", "commandrun"]
timestamp: 2026-09-05T15:20:25.663386+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 6
confidence: 1
---
# Summary

A direct test of himalaya's message send command crashed while parsing the test email. The failure occurred inside mail-parser 0.9.4 and produced a Rust panic with exit code 101 from the himalaya process. This indicates an email parsing issue in the CLI path rather than a successful send.

## Facts
- Created /tmp/him-test.eml containing a test email with From backup-check@hermes, To davec@polymicro.net, Subject hermes himalaya test 10:23, and body himalaya direct test.
- Ran himalaya message send using the contents of /tmp/him-test.eml.
- The process panicked with index out of bounds: the len is 0 but the index is 0, in mail-parser 0.9.4 at /Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/mail-parser-0.9.4/src/core/message.rs:89.
- The shell reported rc=101 for himalaya, while the terminal command exit_code was 0 because the echo command followed the failed send.

## Concepts
- Himalaya CLI
- mail-parser
- Rust panic
- email parsing
- CLI email send

## Files
- `/tmp/him-test.eml`
- `/Users/brew/Library/Caches/Homebrew/cargo_cache/registry/src/index.crates.io-1949cf8c6b5b557f/mail-parser-0.9.4/src/core/message.rs`

_Importance: 6 · Confidence: 1_
