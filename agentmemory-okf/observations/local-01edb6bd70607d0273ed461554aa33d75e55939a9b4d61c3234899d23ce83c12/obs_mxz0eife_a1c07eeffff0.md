---
type: CommandRun
title: List Gmail envelopes via himalaya
description: Routine inbox check showing recent 20 emails
resource: agentmemory://observation/obs_mxz0eife_a1c07eeffff0
tags: ["himalaya CLI", "email envelope listing", "Gmail inbox monitoring", "commandrun"]
timestamp: 2026-12-22T18:00:20.426951+00:00
source: agentmemory
session_id: local-01edb6bd70607d0273ed461554aa33d75e55939a9b4d61c3234899d23ce83c12
importance: 2
confidence: 1
---
# Summary

Himalaya CLI was used to list the 20 most recent Gmail envelopes. The inbox contains several Hermes Agent thread replies from davec@mac.com, a VoIP.ms low-balance notice, two Plex new sign-in alerts, and various newsletters/marketing emails. No errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20
- Account: gmail; page size 20; output truncated by head -40
- Multiple "Re: Hermes Agent" emails from davec@mac.com (IDs 114910, 114906, 114900, 114899)
- VoIP.ms - Low Balance (ID 114903)
- Two "New sign-in to your Plex account" emails (IDs 114902, 114901)
- Other senders: Thingiverse, Kilo, Makera, Quora Suggested Spaces, Quora Digest, and a truncated "We're updating our Terms" email
- Command succeeded with status ok in ~8.8s

## Concepts
- himalaya CLI
- email envelope listing
- Gmail inbox monitoring

_Importance: 2 · Confidence: 1_
