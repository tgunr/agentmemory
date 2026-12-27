---
type: CommandRun
title: Plex Media Server activity polled via shell script
description: Terminal command extracted Plex token and queried local activities endpoint
resource: agentmemory://observation/obs_mxyvr0r1_7b71a7acbc79
tags: ["Plex Media Server", "PlexOnlineToken authentication", "Plex activities API monitoring", "shell scripting", "commandrun"]
timestamp: 2026-12-22T15:50:05.965475+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A shell script retrieved the Plex authentication token from the server preferences file and repeatedly queried the local Plex activities API to monitor current server activity. The single timestamp output indicates no active titles were returned during the poll, suggesting the server was idle or no matching activity was present.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using grep and cut
- Polled http://127.0.0.1:32400/activities?X-Plex-Token=$TOK in a loop of up to 20 iterations with 20-second sleeps
- Tool output was "09:50:05" with exit code 0 and no error; no activity titles were captured
- Command duration was 402ms, timeout set to 450 seconds
- Loop breaks early if no activity title is found

## Concepts
- Plex Media Server
- PlexOnlineToken authentication
- Plex activities API monitoring
- shell scripting

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
