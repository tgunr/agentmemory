---
type: CommandRun
title: Search YouTube URLs across Hermes data
description: Ran grep over kanban, config, memory, and session files
resource: agentmemory://observation/obs_mxylo5fy_fc694529868d
tags: ["grep", "YouTube URL extraction", "Hermes data search", "commandrun"]
timestamp: 2026-12-22T11:07:55.918439+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 3
confidence: 1
---
# Summary

A grep scan of Hermes kanban, configuration, memory, and session files found YouTube Shorts links concentrated on one video ID. The dominant URL appeared 152 times, while a tracking-parameter variant appeared 54 times.

## Facts
- Command searched /home/davec/.hermes/kanban, config.yaml, memory*, and sessions/*.json for YouTube URLs.
- Exit code was 0 with no error.
- Most common URL was https://youtube.com/shorts/Gw9DjR8m4Uw with 152 occurrences.
- A query-parameter variant, https://youtube.com/shorts/Gw9DjR8m4Uw?si=Znll_HiPEoJHScD5, appeared 54 times with a trailing backtick captured by the regex.

## Concepts
- grep
- YouTube URL extraction
- Hermes data search

## Files
- `/home/davec/.hermes/kanban`
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/memory*`
- `/home/davec/.hermes/sessions/*.json`

_Importance: 3 · Confidence: 1_
