---
type: discovery
title: Apple Notes editing skill documentation
description: Skill docs explain osascript edits after read-only apple-mcp access
resource: agentmemory://observation/obs_mt2xsucr_ee3f2f37c6c1
tags: ["Apple Notes", "AppleScript", "osascript", "apple-mcp", "RTFD", "credential management", "token validation", "discovery"]
timestamp: 2026-08-21T12:40:03.240649+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 7
confidence: 1
---
# Summary

The skill documentation explains that Apple Notes edits must use AppleScript via osascript because apple-mcp notes is read-only. It warns that plaintext edits silently fail on RTFD notes and that computer_use can contaminate notes, so edits should target body HTML and verify by search. It also covers transient create timeouts, stale duplicate notes, and validating Hugging Face tokens without exposing secrets.

## Facts
- The apple-notes skill describes reading Apple Notes with the read-only apple-mcp notes tool (search, list, create) and editing only through AppleScript run by osascript.
- Use mcp__apple_mcp__notes with operation=search and searchText to locate a note; results return title and body as data, and matches can be ambiguous so disambiguate by full title.
- Notes are RTFD; setting the plaintext property is read-only and can silently fail, so edit the body HTML property and return the list of changed notes to confirm the branch fired.
- Verify edits by rerunning the search and checking the new text and that no other note changed; computer_use is unreliable for editing and can type into the wrong note, so prefer osascript for writes.
- apple-mcp create can hit transient AppleEvent timeout -2700, so search before retrying; stale duplicate notes can exist and edits should target the current note, asking before deleting stale ones.
- API keys may be kept in the Apple Notes folder "API Keys" synced with keys.zsh; Hugging Face tokens can be validated with a curl whoami-v2 request where 200 means valid and 401 means dead.

## Concepts
- Apple Notes
- AppleScript
- osascript
- apple-mcp
- RTFD
- credential management
- token validation

## Files
- `apple/apple-notes/SKILL.md`

_Importance: 7 · Confidence: 1_
