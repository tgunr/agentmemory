---
type: CommandRun
title: List Junk folder emails via himalaya CLI
description: Ran himalaya envelope list for default and gmail Junk accounts
resource: agentmemory://observation/obs_mxwnria9_1306df1df904
tags: ["himalaya email CLI", "envelope list", "junk folder", "commandrun"]
timestamp: 2026-12-21T02:30:59.409870+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

A terminal command listed the most recent 10 envelopes in the Junk folder for two email accounts using the himalaya CLI. The default account returned 10 junk messages with subjects ranging from paper size trivia to marketing offers, while the gmail account's Junk folder was empty. The operation completed successfully with no errors.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list --account default -m Junk -s 10 and --account gmail -m Junk -s 10
- Default account Junk folder contains 10 emails dated Dec 20-21, 2026 from senders including History Facts, MyChart Christmas Offer, Legacybox, eyster appliance, GovRateAlerts, Dripping Wet, Fabletics Scrubs, she's Need it, styleweave, Disney+
- Gmail Junk folder is empty (header only, no rows)
- Command exited with code 0, no error, duration 1433ms

## Concepts
- himalaya email CLI
- envelope list
- junk folder

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
