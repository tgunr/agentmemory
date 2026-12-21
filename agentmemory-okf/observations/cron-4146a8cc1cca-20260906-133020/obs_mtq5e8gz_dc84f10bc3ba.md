---
type: Error
title: himalaya CLI: "message list" subcommand not recognized
description: Attempted to list an envelope with himalaya message list --account default envelope 112080
resource: agentmemory://observation/obs_mtq5e8gz_dc84f10bc3ba
tags: ["himalaya CLI", "email envelope listing", "CLI subcommand error", "error"]
timestamp: 2026-09-06T18:31:20.625643+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_133020
importance: 2
confidence: 1
---
# Summary

A terminal command using the himalaya email CLI failed because "message list" is not a valid subcommand; the CLI expects a different command structure under "himalaya message". This indicates the envelope listing must be done via a different subcommand (e.g., "himalaya envelope list") or by checking "--help" output.

## Facts
- Command run: himalaya message list --account default envelope 112080 (timeout 120)
- Error: "unrecognized subcommand 'list'"
- Usage shown: himalaya message [OPTIONS] <COMMAND>
- Reported exit_code 0 despite the error (tool reported error: null)
- Correct approach is likely a different subcommand such as "himalaya envelope list" or "--help" on message

## Concepts
- himalaya CLI
- email envelope listing
- CLI subcommand error

_Importance: 2 · Confidence: 1_
