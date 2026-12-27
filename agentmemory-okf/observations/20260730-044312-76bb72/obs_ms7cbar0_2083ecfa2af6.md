---
type: CommandRun
title: Found profiles navigation item in App.tsx
description: grep output showing route definition at line 213
resource: agentmemory://observation/obs_ms7cbar0_2083ecfa2af6
tags: ["React navigation route configuration", "App.tsx route definitions", "commandrun"]
timestamp: 2026-07-30T09:57:41.289494+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched App.tsx for profile-related navigation entries. The result identified a route definition on line 213 mapping the /profiles path to a "Profiles" label using the Users icon, confirming how profiles navigation is structured in the app.

## Facts
- File: /Users/davec/.hermes/hermes-agent/web/src/App.tsx
- Line 213: { path: "/profiles", labelKey: "profiles", label: "Profiles", icon: Users }
- Command searched for profile-related navigation entries with icon/render/nav/list keywords

## Concepts
- React navigation route configuration
- App.tsx route definitions

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`

_Importance: 4 · Confidence: 1_
