---
type: FileRead
title: Read plex-support-watch.py
description: Inspecting email parsing logic in support script
resource: agentmemory://observation/obs_mxnmzqsm_a45321530055
tags: ["email multipart parsing", "regex content cleaning", "HTML unescaping", "Python email handling", "fileread"]
timestamp: 2026-12-14T18:59:28.486619+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 3
confidence: 1
---
# Summary

The user read a portion of the plex-support-watch.py script to examine how email bodies are processed. The code includes logic for handling multipart messages and cleaning up HTML/text content using regex.

## Facts
- File path: /Users/davec/.hermes/scripts/plex-support-watch.py
- Lines 61-90 contain the `plain_text(msg)` function
- The function handles multipart email messages, extracting text/plain and text/html
- It uses regex to strip script/style tags and HTML tags if text is missing
- It specifically removes a "Please type your reply above this line" delimiter

## Concepts
- email multipart parsing
- regex content cleaning
- HTML unescaping
- Python email handling

## Files
- `/Users/davec/.hermes/scripts/plex-support-watch.py`

_Importance: 3 · Confidence: 1_
