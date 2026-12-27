---
type: discovery
title: Obsidian vault registration status for basic-memory
description: Investigated whether basic-memory is configured as an Obsidian vault
resource: agentmemory://observation/obs_mtg1o1w6_281dbe65cbf7
tags: ["Obsidian vault configuration", "basic-memory", "discovery"]
timestamp: 2026-08-30T16:49:18.484023+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

Checked the filesystem and Obsidian app support config to determine whether basic-memory is already set up as an Obsidian vault. It is registered in obsidian.json and has a .obsidian directory, but is not marked open in the current Obsidian session.

## Facts
- ~/basic-memory is a symlink to .startup/basic-memory
- A .obsidian directory already exists inside basic-memory (created Jan 23 2026) with app.json, appearance.json, core-plugins.json, workspace.json
- obsidian.json registers basic-memory as a vault at /Users/davec/basic-memory (id 3f8af3cc19e42cf8)
- basic-memory vault entry has no "open": true flag, unlike the AI, Main, and Sandbox vaults

## Concepts
- Obsidian vault configuration
- basic-memory

## Files
- `/Users/davec/basic-memory/.obsidian`
- `/Users/davec/Library/Application Support/obsidian/obsidian.json`

_Importance: 3 · Confidence: 1_
