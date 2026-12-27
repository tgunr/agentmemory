---
type: CommandRun
title: himalaya version check and date filter syntax error
description: himalaya v2.1.0; envelope list date filter argument invalid
resource: agentmemory://observation/obs_my0sp3e3_d016e72ac720
tags: ["himalaya CLI", "email envelope filtering", "commandrun"]
timestamp: 2026-12-24T00:00:09.579463+00:00
source: agentmemory
session_id: local-6e1ce46bf122d1d7c428fe26a6c9fccab7c95abb4a69161dde3b8f77402a72ea
importance: 3
confidence: 1
---
# Summary

Verified himalaya CLI is available at v2.1.0 and attempted to list envelopes for 2026-12-23. The positional 'date' argument is not accepted; correct filtering syntax must be determined via --help.

## Facts
- himalaya v2.1.0 installed (macos aarch64, with smtp/imap/jmap/gmail/msgraph/maildir support)
- Command `himalaya envelope list --account default date 2026-12-23` failed with "unexpected argument 'date' found"
- Date filtering requires different CLI option syntax than positional 'date' argument

## Concepts
- himalaya CLI
- email envelope filtering

_Importance: 3 · Confidence: 1_
