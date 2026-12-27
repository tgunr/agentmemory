---
type: CommandRun
title: List and count recent email senders via Himalaya
description: Summarized sender frequency from the latest 60 envelopes
resource: agentmemory://observation/obs_my0hzxki_37c1faf97038
tags: ["email triage", "Himalaya CLI", "sender frequency", "commandrun"]
timestamp: 2026-12-23T19:00:39.474055+00:00
source: agentmemory
session_id: local-85a91fafda6ad320e00ea7cdc3b44c474541ff2dbc4ab9d1c6337c552963c940
importance: 2
confidence: 1
---
# Summary

A Himalaya command listed recent email envelopes and counted messages by sender. The inbox view shows X as the most frequent recent sender, followed by two senders with five messages each, with many other senders represented once.

## Facts
- Command ran successfully with exit code 0
- Processed 60 envelopes using /opt/homebrew/bin/himalaya envelope list --account default --page-size 60
- Most frequent sender was X with 7 messages
- support@filefinity.com and davec@carltontc.com each had 5 messages
- Brian Roemmele from The Brian Roemmele Report had 2 messages
- Remaining listed senders each had 1 message

## Concepts
- email triage
- Himalaya CLI
- sender frequency

_Importance: 2 · Confidence: 1_
