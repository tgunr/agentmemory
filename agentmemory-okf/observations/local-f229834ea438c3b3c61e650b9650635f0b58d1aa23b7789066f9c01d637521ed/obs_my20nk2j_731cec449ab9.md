---
type: CommandRun
title: Himalaya Gmail envelope search returned empty results
description: Terminal search for Gmail messages after 2026-12-23 not flagged seen
resource: agentmemory://observation/obs_my20nk2j_731cec449ab9
tags: ["himalaya CLI", "Gmail envelope search", "email filtering", "terminal command", "commandrun"]
timestamp: 2026-12-24T20:30:40.987773+00:00
source: agentmemory
session_id: local-f229834ea438c3b3c61e650b9650635f0b58d1aa23b7789066f9c01d637521ed
importance: 3
confidence: 1
---
# Summary

The terminal executed a himalaya CLI envelope search against the Gmail account for messages dated after 2026-12-23 that are not flagged as seen, applying sender exclusions and a 25-result cap. The command completed successfully in 1218 ms with no errors, but the output table was empty, indicating no matching emails were found in the sampled window.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 30 "after 2026-12-23 and not flag seen", output filtered with grep -v and head -25
- Exit code: 0, error: null, duration: 1218 ms, status: ok
- Result table headers: ID, FLAGS, SUBJECT, FROM, DATE, SIZE; zero data rows returned
- Excluded sender patterns via grep: MyMiniFactory, Plex, Termly, VEVOR, Nextdoor, Google AI, Brilliant, Google Notifications, Makera, Quora, Google Cloud, VoIP
- Task ID: cron:4146a8cc1cca:d4f40c0ee96c40b5bd289534e55b5025

## Concepts
- himalaya CLI
- Gmail envelope search
- email filtering
- terminal command

_Importance: 3 · Confidence: 1_
