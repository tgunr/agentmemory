---
type: Search
title: Search for profile-related patterns in session hooks
description: Searching for 'profile.next' or 'profile:' in session hook directory
resource: agentmemory://observation/obs_muqjxjgh_9cb4ec5816eb
tags: ["session management", "profile switching", "slash commands", "gateway requests", "search"]
timestamp: 2026-10-02T05:57:58.334713+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

The search identified how profiles are handled during session resumption and via slash commands. Profiles are integrated into the session gateway requests and used to determine the backend context for new chats.

## Facts
- Found 237 matches for profile-related patterns in the session hooks directory.
- submit.ts uses 'profile' in session.resume gateway requests and transcript refreshing.
- slash.ts implements a '/profile' command to select the target profile for new chats.
- A profile is considered per-session; mid-stream profile changes point to the profile's backend for the next new chat/draft.

## Concepts
- session management
- profile switching
- slash commands
- gateway requests

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`

_Importance: 5 · Confidence: 1_
