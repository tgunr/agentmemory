---
type: CommandRun
title: Inspected Hermes profiles and 20261029_2330 session dumps
description: Terminal ls and grep command for Hermes profile and session directories
resource: agentmemory://observation/obs_mvulzzmi_b89c9f49bbad
tags: ["Hermes agent profiles", "session request dumps", "filesystem inspection", "commandrun"]
timestamp: 2026-10-30T06:46:38.869108+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 2
confidence: 1
---
# Summary

The terminal command inspected Hermes profile directories and searched session locations for files tagged 20261029_2330. It found many request dump JSON files in the top-level sessions directory, while the profile-specific session search did not show matches in the captured output. This helps locate session artifacts for debugging or recovery, but the output was too large to list completely.

## Facts
- Profiles listed under /Users/davec/.hermes/profiles: ai, cc, default, designer, ollama, systems, worker.
- A grep for 20261029_2330 matched many request_dump_*.json files under /Users/davec/.hermes/sessions.
- Files include request_dump_20261029_231630_f90a63_20261029_233029_961242.json and a series from 20261029_233055_974394 with later suffix timestamps.
- The captured output was truncated after numerous request-dump entries, and no profile-specific session paths appeared in the captured portion.

## Concepts
- Hermes agent profiles
- session request dumps
- filesystem inspection

## Files
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/sessions`
- `/Users/davec/.hermes/sessions/request_dump_20261029_231630_f90a63_20261029_233029_961242.json`

_Importance: 2 · Confidence: 1_
