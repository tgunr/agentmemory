---
type: CommandRun
title: Found Profiles navigation entry in App.tsx
description: Grep search for profile navigation items and icons
resource: agentmemory://observation/obs_ms7cflxn_a0984fc26a8a
tags: ["React navigation configuration", "Route icon mapping", "commandrun"]
timestamp: 2026-07-30T10:01:02.407999+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 2
confidence: 1
---
# Summary

A terminal grep command searched App.tsx for navigation-related profile patterns and found a route definition on line 213 mapping "/profiles" to a "Profiles" label with a "Users" icon. This identifies the navigation configuration for the profiles section in the web application.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/web/src/App.tsx for profile/account navigation patterns
- Line 213 contains route: { path: "/profiles", labelKey: "profiles", label: "Profiles", icon: Users }
- Icon component used is "Users" from a UI icon library
- Exit code 0, no errors

## Concepts
- React navigation configuration
- Route icon mapping

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`

_Importance: 2 · Confidence: 1_
