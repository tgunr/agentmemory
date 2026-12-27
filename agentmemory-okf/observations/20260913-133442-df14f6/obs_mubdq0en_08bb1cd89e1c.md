---
type: Observation
title: Apple Notes skill: read via apple-mcp, edit via osascript body
description: Loaded the apple-notes skill documenting safe reading and editing of Apple Notes, including RTFD and token pitfalls.
resource: agentmemory://observation/obs_mubdq0en_08bb1cd89e1c
tags: ["Apple Notes", "osascript / AppleScript", "RTFD HTML body editing", "apple-mcp read-only limitations", "stale duplicate notes", "HuggingFace token validation", "observation"]
timestamp: 2026-09-21T15:07:36.713766+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 7
confidence: 1
---
# Summary

The agent loaded the apple-notes skill, which documents reading notes through the read-only apple-mcp and editing through osascript because plaintext edits silently fail. Key pitfalls include RTFD HTML body targeting, computer_use contamination of notes, transient create timeouts, and stale duplicate entries with token validation via HuggingFace's whoami-v2 endpoint. This matters because edits to the user's API-key store must follow these paths to avoid no-op writes or contaminating the wrong note.

## Facts
- apple-notes skill v1.0.0: edit Apple Notes via osascript; the apple-mcp notes tool is read-only (operations search, list, create) and cannot edit or delete.
- Notes are RTFD: setting the plaintext property is read-only and silently swallowed inside a try block, so edits appear to succeed but change nothing; always edit the body (HTML) property.
- Edit scripts should return the list of notes actually changed so an empty return confirms nothing matched; match by exact name of n (examples: KILO_API_KEY, HUGGINGFACE_TOKENS, HuggingFace Token) and guard each branch in a try.
- Verify edits by re-running the apple-mcp search for the note and confirming the new text is present and no other note was touched.
- computer_use on Notes is unreliable: the SOM tree does not expose note bodies or the top-right search field as clickable indices, and a stray type once injected text into the KILO_API_KEY note; prefer osascript and use computer_use only for read-only browsing.
- apple-mcp create can hit transient AppleEvent timeouts ("AppleEvent timed out. (-2700)"); the note may or may not exist, so search first and retry once if absent.
- Stale duplicate notes are common (e.g. HuggingFace Token flagged as replaced by HUGGINGFACE_TOKENS); edit the current note and ask before deleting stale ones.
- Token validation: curl https://huggingface.co/api/whoami-v2 with a Bearer token; 200 means valid, 401 means dead; the Notes HuggingFace Token entry was stale with a dead CSM token, and a valid token was identified.
- Related skill: mcp-server-relocation; reference file references/osascript-templates.md contains working edit, debug-name, and token-check scripts.

## Concepts
- Apple Notes
- osascript / AppleScript
- RTFD HTML body editing
- apple-mcp read-only limitations
- stale duplicate notes
- HuggingFace token validation

## Files
- `apple/apple-notes/SKILL.md`
- `/Users/davec/.hermes/skills/apple/apple-notes/references/osascript-templates.md`

_Importance: 7 · Confidence: 1_
