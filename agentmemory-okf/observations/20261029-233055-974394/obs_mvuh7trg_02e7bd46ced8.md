---
type: Search
title: Located gatewayRequest and profileLabel definitions in desktop src
description: Grep across store/projects.ts, store/profile.ts, types/hermes.ts
resource: agentmemory://observation/obs_mvuh7trg_02e7bd46ced8
tags: ["gateway request helper", "profile label", "ProfileInfo type", "search"]
timestamp: 2026-10-30T04:32:46.441476+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

Searched the desktop app source to locate the gatewayRequest helper and profileLabel/ProfileInfo definitions. These are the key touchpoints for project and profile data fetching in the Hermes desktop app.

## Facts
- gatewayRequest<T> defined at store/projects.ts:298
- gatewayRequestOn<T> defined at store/projects.ts:344
- gatewayRequestOn called at store/projects.ts lines 426, 531, 545
- profileLabel exported at store/profile.ts:47
- ProfileInfo interface defined at types/hermes.ts:1148

## Concepts
- gateway request helper
- profile label
- ProfileInfo type

## Files
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/store/profile.ts`
- `apps/desktop/src/types/hermes.ts`

_Importance: 2 · Confidence: 1_
