---
type: Search
title: Search for profile-related theme preferences
description: Searching for skin, mode, and per-profile pattern matches in TypeScript files
resource: agentmemory://observation/obs_mwz84fqf_c7ce14d3aaf1
tags: ["per-profile theme management", "preference resolution", "skinPref", "modePref", "search"]
timestamp: 2026-11-27T16:56:44.967178+00:00
source: agentmemory
session_id: local-19768e2df724332c0037199b046fc9408605be6500646fa6ed6503623977f40c
importance: 5
confidence: 1
---
# Summary

The search identifies how theme preferences (skin and mode) are resolved and assigned on a per-profile basis. This reveals the mechanism for managing individual user/bot interface settings within the desktop application.

## Facts
- Found 215 matches related to skinPref, modePref, per-profile, and profileSkin.
- profile-share.ts uses skinPref.resolve(key) and modePref.resolve(key) to manage desktop appearance based on profile keys.
- profile-theme.test.ts contains tests for per-profile theme inheritance, specifically testing modePref.assign and resolve.

## Concepts
- per-profile theme management
- preference resolution
- skinPref
- modePref

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile-share.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/themes/profile-theme.test.ts`

_Importance: 5 · Confidence: 1_
