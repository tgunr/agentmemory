---
type: CommandRun
title: Queried Plex Media Server for Rockin and Various artists
description: Extracted Plex token from Preferences.xml and filtered library section 6 artists
resource: agentmemory://observation/obs_mxyy6bht_615a6ba6cfda
tags: ["Plex Media Server API", "curl HTTP request", "authentication token extraction", "commandrun"]
timestamp: 2026-12-22T16:57:58.961956+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command retrieved a Plex authentication token from the server preferences file, then called the Plex Media Server API to list artists in library section 6 matching 'Rockin' or 'Various'. The query returned six matches including 'Rockin' Jukebox' and multiple 'Various Artists' entries. The command completed successfully and was auto-approved.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried http://127.0.0.1:32400/library/sections/6/all?type=8&X-Plex-Token=$TOK via curl with 60s timeout
- Python script parsed XML Directory elements and filtered titles containing 'rockin' or 'various' case-insensitively
- Results: ratingKey 2260018 "Rockin' Jukebox", 47816 'Various Artists', 12360 'Various Artists', 12083 'Various Artists', 29213 'Various Cruelties', 17931 'Various Mixed By Sasha'
- Command exit code 0, duration 1387ms, no errors; auto-approved by saved 'always' approval

## Concepts
- Plex Media Server API
- curl HTTP request
- authentication token extraction

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
