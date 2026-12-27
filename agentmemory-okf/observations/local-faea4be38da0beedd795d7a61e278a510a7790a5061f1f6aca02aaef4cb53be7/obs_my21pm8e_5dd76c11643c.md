---
type: CommandRun
title: Himalaya CLI lists Gmail envelopes for Dec 23-24, 2026
description: Terminal command filtered recent emails excluding Hermes Agent replies
resource: agentmemory://observation/obs_my21pm8e_5dd76c11643c
tags: ["Himalaya CLI", "email envelope listing", "Gmail account", "commandrun"]
timestamp: 2026-12-24T21:00:16.718025+00:00
source: agentmemory
session_id: local-faea4be38da0beedd795d7a61e278a510a7790a5061f1f6aca02aaef4cb53be7
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to enumerate Gmail envelope headers, filtering for messages dated December 23-24, 2026 while excluding Hermes Agent replies. The command returned successfully with ~60 email entries showing IDs, subjects, senders, timestamps, and sizes, including holiday promotions, security notifications, and a Google Cloud billing alert.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60
- Output filtered with grep for dates 2026-12-23 and 2026-12-24, excluding 'Re: Hermes Agent'
- Command completed successfully in 942ms with no errors
- Task ID: cron:4146a8cc1cca:6416ece108fb4b2e9437954826652045
- Listed emails from senders including MyMiniFactory, Plex, Google Cloud Platform, Brilliant, VoIP.ms, Makera, Quora Digest
- Email subjects include Winter BLOWOUT, Merry Christmas Partner Summit, billing past due alert, Final 48 Hours Christmas Sale

## Concepts
- Himalaya CLI
- email envelope listing
- Gmail account

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
