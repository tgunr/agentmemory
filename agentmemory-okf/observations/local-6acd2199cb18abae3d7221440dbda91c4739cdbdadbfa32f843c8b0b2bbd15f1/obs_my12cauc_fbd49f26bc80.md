---
type: CommandRun
title: Checked Himalaya CLI version and envelope listing syntax
description: Attempted to list mail envelopes for 2026-12-23 using himalaya.
resource: agentmemory://observation/obs_my12cauc_fbd49f26bc80
tags: ["himalaya CLI", "mail envelope listing", "CLI argument parsing", "commandrun"]
timestamp: 2026-12-24T04:30:08.868488+00:00
source: agentmemory
session_id: local-6acd2199cb18abae3d7221440dbda91c4739cdbdadbfa32f843c8b0b2bbd15f1
importance: 3
confidence: 1
---
# Summary

The agent checked the local Himalaya mail CLI and tried to retrieve envelopes for a specific date. The version command succeeded, but the envelope listing failed because this himalaya build does not accept `date` as a direct argument. This means any scheduled mail workflow using that syntax needs to be adjusted to the correct himalaya envelope options.

## Facts
- Himalaya version is v2.1.0, built for macOS aarch64.
- Enabled features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir.
- The command `himalaya envelope list --account default date 2026-12-23` failed with "unexpected argument 'date' found".
- Usage shown is `himalaya envelope list [OPTIONS]`, indicating the date argument must be supplied through supported options instead.
- The overall tool invocation reported exit_code 0.

## Concepts
- himalaya CLI
- mail envelope listing
- CLI argument parsing

_Importance: 3 · Confidence: 1_
