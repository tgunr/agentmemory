---
type: CommandRun
title: Diagnosed hung Music app with high CPU on macOS
description: Terminal diagnostic on user device; Music process PID 34799 at 98.2% CPU
resource: agentmemory://observation/obs_my23yy6n_6bfeb0233955
tags: ["macOS Music app", "CoreData", "XPC", "osascript", "proceso Music con CPU alto", "commandrun"]
timestamp: 2026-12-24T22:03:31.343642+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was run to determine why the Music app was unresponsive. The osascript call to get the current track timed out after 15 seconds, and process inspection showed Music (PID 34799) consuming 98.2% CPU for over 12 hours. Logs revealed repeated CoreData XPC synchronousRemoteObjectProxyWithErrorHandler errors against the Music library store in Application Support, indicating the app is stuck on a library/database operation.

## Facts
- Command timed out (rc=124) getting current track via osascript from Music app
- Music process PID 34799: 98.2% CPU, 432:31.93 time, 12:36:50 elapsed, state R
- CoreData XPC errors from store 'file:///Users/davec/Library/Application%20Support/Ad' repeated at 15:53:35-15:53:36 -0600
- Task ID local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192, duration 17395ms
- Error filter excluded MediaPlaybackCore, FigPlayer, MusicKit, SiriEntity, MediaRemote, CardDAV, SQL, AMSURLSession, AppleMediaServices, iTunesCloud, SocialLayer, Audio

## Concepts
- macOS Music app
- CoreData
- XPC
- osascript
- proceso Music con CPU alto

## Files
- `/Users/davec/Library/Application Support/Ad`

_Importance: 5 · Confidence: 1_
