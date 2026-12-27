---
type: CommandRun
title: himalaya CLI lists Gmail email envelopes
description: Terminal command listing 15 recent email headers from Gmail account
resource: agentmemory://observation/obs_my21phw6_fe34f5ab1ce1
tags: ["himalaya CLI", "Gmail", "email envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-24T21:00:11.094255+00:00
source: agentmemory
session_id: local-faea4be38da0beedd795d7a61e278a510a7790a5061f1f6aca02aaef4cb53be7
importance: 3
confidence: 1
---
# Summary

A terminal command executed the himalaya CLI to list the 15 most recent email envelopes from a Gmail account. The command completed successfully with exit code 0 in 712 ms, returning a table of headers dominated by "Re: Hermes Agent" correspondence from davec@mac.com alongside several flagged marketing and notification emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2>&1 | tail -30
- Exit code: 0, duration: 712 ms, status: ok, no error
- 15 email envelopes returned, IDs 114999 through 115013
- Most messages are "Re: Hermes Agent" threads from davec@mac.com dated 2026-12-24
- Flagged emails include marketing from MyMiniFactory, Plex sign-in alert, Termly Partner Summit, VEVOR, and Nextdoor

## Concepts
- himalaya CLI
- Gmail
- email envelope listing
- terminal command

_Importance: 3 · Confidence: 1_
