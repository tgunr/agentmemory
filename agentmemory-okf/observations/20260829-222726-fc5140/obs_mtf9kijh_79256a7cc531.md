---
type: CommandRun
title: Investigated HERMES_HOME env and active profile discovery
description: Terminal inspection of PID 44069 environment and ~/.hermes state
resource: agentmemory://observation/obs_mtf9kijh_79256a7cc531
tags: ["HERMES_HOME environment variable", "active profile discovery", "readActiveDesktopProfile", "desktop app backendArgs profile", "commandrun"]
timestamp: 2026-08-30T03:42:44.184864+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Ran terminal commands to check PID 44069's HERMES_HOME environment variable and discover how the active profile is stored. Confirmed HERMES_HOME=/Users/davec/.hermes. Found no obvious active profile marker in ~/.hermes root files, but located desktop app source showing readActiveDesktopProfile() is used to determine the active profile and pass it as --profile to the backend.

## Facts
- PID 44069 has HERMES_HOME=/Users/davec/.hermes set in its environment
- No explicit active_profile/current_profile/selected_profile marker found in ~/.hermes root JSON/state files
- Session dump JSON files exist under ~/.hermes/sessions/
- Desktop app source exists at ~/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- electron-main.mjs lines 29082-29084 call readActiveDesktopProfile() and pass --profile to backendArgs

## Concepts
- HERMES_HOME environment variable
- active profile discovery
- readActiveDesktopProfile
- desktop app backendArgs profile

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 5 · Confidence: 1_
