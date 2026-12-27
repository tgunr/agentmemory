---
type: CommandRun
title: List recent Trash emails from iCloud and Gmail accounts
description: himalaya envelope list for Trash folders on both accounts
resource: agentmemory://observation/obs_my0pjjqc_15266694d5fc
tags: ["himalaya CLI", "email trash listing", "multi-account mail", "commandrun"]
timestamp: 2026-12-23T22:31:51.972639+00:00
source: agentmemory
session_id: local-257a75407ec8f099e887527e3b269f4f13ac029da6cd8e269373313d4158afcd
importance: 2
confidence: 1
---
# Summary

Ran himalaya to fetch the 10 most recent trashed emails from both iCloud (default) and Gmail accounts. Output includes message IDs, subjects, senders, and timestamps. No errors occurred.

## Facts
- iCloud Trash top 10: IDs 111594-111603, senders include DoorDash, Golden, X, Whataburger, Harbor Freight, Freya, No Grid Survival Projects, Kickstarter Innovation, Sexualagent
- Gmail Trash top 10: IDs 106249-106258, senders include Dave Carlton, Samantha Scott, Plex, VoIP.ms, Kilo, Thingiverse, Greenlite Holdings, GitHub, Internxt, Starlink
- Command used himalaya envelope list with -s 10 for both accounts; exit code 0

## Concepts
- himalaya CLI
- email trash listing
- multi-account mail

_Importance: 2 · Confidence: 1_
