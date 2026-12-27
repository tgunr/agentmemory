---
type: CommandRun
title: Himalaya CLI envelope list fails with invalid date argument
description: Terminal command checked himalaya version and attempted to list envelopes for specific dates
resource: agentmemory://observation/obs_my3nkst0_4f7998e1f7e6
tags: ["CLI command validation", "himalaya email client", "envelope list subcommand", "commandrun"]
timestamp: 2026-12-26T00:00:09.684549+00:00
source: agentmemory
session_id: local-1205adfeee43aea29da87324d7613b3213aef278cbbb659dd1dac6fcb0a4469a
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya CLI version and list email envelopes for December 24-25, 2026. The version check succeeded, showing himalaya v2.1.0 with multiple backend features compiled in. However, the envelope list subcommand does not accept a positional date argument, producing usage errors for both dates while the overall process still exited with code 0.

## Facts
- himalaya v2.1.0 installed on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya envelope list --account default date 2026-12-24 and date 2026-12-25
- Both envelope list calls failed with: error: unexpected argument 'date' found
- Process exit code was 0 despite the subcommand errors

## Concepts
- CLI command validation
- himalaya email client
- envelope list subcommand

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
