---
type: Search
title: Single-profile search surfaced Hermes Desktop profile limitation
description: Session search for "single profile" found prior guidance and process diagnostics about Hermes profiles.
resource: agentmemory://observation/obs_mu5fdf9q_04950a45a74b
tags: ["Hermes profiles", "Hermes Desktop GUI single-profile limitation", "Hermes TUI ai chat", "HERMES_PROFILE environment variable", "session search", "search"]
timestamp: 2026-09-17T11:07:11.627005+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 6
confidence: 1
---
# Summary

The search surfaced a prior session about organizing Hermes sessions by profile. Key evidence shows the Desktop GUI cannot select non-default profiles, while TUI or dashboard commands can, and the included diagnostics inspected running Hermes processes to investigate a profile-related issue.

## Facts
- session_search mode discover with detail adaptive returned one result for query "single profile".
- Result session 20260704_060740_10e996 is titled "Hermes Desktop Organization Best Practices", dated July 04 2026 06:07 AM, source tui, model kilo-auto/efficient, matched assistant message ID 16109.
- Snippet states Hermes Desktop GUI sessions are always in the default profile regardless of --profile; the workaround is to use "ai chat" in the TUI or "ai dashboard" for the ai profile, making the Desktop GUI effectively single-profile/default only.
- Included assistant message ID 16105 inspected Hermes processes with ps aux, checked Hermes.app processes, and attempted to read HERMES_PROFILE from PID 11815.
- A follow-up assistant message reported finding the problem at PID 2848 running /Users/davec/.hermes/hermes-agent/venv/bin/python3 ... hermes -p ai de... but the output was truncated.

## Concepts
- Hermes profiles
- Hermes Desktop GUI single-profile limitation
- Hermes TUI ai chat
- HERMES_PROFILE environment variable
- session search

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python3`

_Importance: 6 · Confidence: 1_
