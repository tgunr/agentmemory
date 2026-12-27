---
type: Error
title: Himalaya envelope list date argument rejected
description: Cron task tried to list emails for 2026-12-23 and 2026-12-24 using an invalid himalaya CLI option
resource: agentmemory://observation/obs_my1f7by4_413b30cfc808
tags: ["himalaya CLI", "email envelope listing", "CLI argument error", "cron task", "date filtering", "error"]
timestamp: 2026-12-24T10:30:12.028363+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

A cron task attempted to retrieve email envelopes for two dates using the himalaya CLI. The date argument is not accepted by envelope list, so the command failed to retrieve any messages. This blocks date-based email scanning until the correct himalaya flag or alternative query method is identified.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-23 --page-size 50, then repeated for 2026-12-24.
- Both invocations returned "error: unexpected argument 'date' found" with usage showing "himalaya envelope list [OPTIONS]".
- The pipe to tail -40 captured the errors, but exit_code was 0, so the failure was not signaled by a non-zero exit status.
- No email envelopes or message data were returned for either date.

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument error
- cron task
- date filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
