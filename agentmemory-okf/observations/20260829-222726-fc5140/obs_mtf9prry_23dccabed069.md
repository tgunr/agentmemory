---
type: Search
title: Search built desktop assets for profile config references
description: Content search for active_profile / activeProfilePath / profiles config.yaml patterns in dist assets
resource: agentmemory://observation/obs_mtf9prry_23dccabed069
tags: ["built assets search", "profile management", "active profile config resolution", "minified bundle false positives", "desktop app code splitting", "config.yaml profiles", "search"]
timestamp: 2026-08-30T03:46:49.434612+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

A grep across the built Electron/desktop assets found only 3 matches, all inside minified bundles. Two matches (drag-and-drop strings in index-BJTmAFR6.js and locale/parsing helpers in i18n-BhnXb6-j.js) are unrelated false positives; only profiles-DUuckQXw.js is plausibly profile-related. This indicates the bundle is minified and profile config path logic (active_profile, profiles/*/config.yaml) must be inspected in the source, not dist, to understand how the active profile is resolved. The presence of separate profile-Cypx57HN.js and profiles-DUuckQXw.js chunks confirms a dedicated profile-management UI module.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets
- Pattern searched: \.active_profile|activeProfilePath|profiles/.*/config\.yaml|profileName (target: content)
- total_count = 3 matches, all in minified/bundled JS (no readable config-path logic)
- Match in profiles-DUuckQXw.js line 1: bundled module importing from rolldown-runtime, i18n, profile, vendor-react, IconAlertTriangle, IconDeviceFloppy, button, and panel chunks
- Match in index-BJTmAFR6.js line 350: false positive — drag-and-drop accessibility announcements (active.id / over.id strings in English)
- Match in i18n-BhnXb6-j.js line 7: false positive — regex/index parsing helpers extracting a name from bracketed strings, plus locale list including "under-window", "popo..."
- Profile-related code is split into a dedicated chunk profile-Cypx57HN.js and profiles-DUuckQXw.js, suggesting a per-profile UI feature in the desktop app
- Because assets are minified, the profile config path resolution cannot be traced from dist output; source files are needed

## Concepts
- built assets search
- profile management
- active profile config resolution
- minified bundle false positives
- desktop app code splitting
- config.yaml profiles

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/profiles-DUuckQXw.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/index-BJTmAFR6.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/i18n-BhnXb6-j.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/profile-Cypx57HN.js`

_Importance: 3 · Confidence: 1_
