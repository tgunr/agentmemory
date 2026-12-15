---
type: file_write
title: Create AppleScript to locate Hugging Face notes
description: Generating script to extract specific note metadata from Apple Notes
resource: agentmemory://observation/obs_mt2xxep7_a78275d9b5f3
tags: ["AppleScript", "Apple Notes automation", "metadata extraction", "file_write"]
timestamp: 2026-08-21T12:43:36.232737+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

An AppleScript was written to /tmp/locate_hf.applescript to automate the discovery of notes related to Hugging Face. This will allow for programmatic extraction of note metadata including container and account details.

## Facts
- The script iterates through all notes in the Apple Notes application.
- It filters for notes containing "Hugg" or "HUGGING" in the title.
- It extracts note name, folder name, and account name.
- Output format is a structured string: TITLE=[...] FOLDER=[...] ACCOUNT=[...]

## Concepts
- AppleScript
- Apple Notes automation
- metadata extraction

## Files
- `/tmp/locate_hf.applescript`

_Importance: 4 · Confidence: 1_
