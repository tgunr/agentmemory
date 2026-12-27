---
type: Search
title: Search for app identity references in features.rs
description: Pattern: app_id|OpenWarp|openwarp|WarpOss in features.rs
resource: agentmemory://observation/obs_mudvvnrq_f16fe7d28857
tags: ["feature flags", "OpenWarp launch modal", "search"]
timestamp: 2026-09-23T09:11:25.715387+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 0.9
---
# Summary

A search for app identity strings in the features file returned a single match referencing the OpenWarpLaunchModal feature flag. This suggests the codebase uses feature flags rather than hardcoded app identity strings in this file.

## Facts
- Only 1 match found in /Users/davec/Work/openwarp/app/src/features.rs
- Match at line 419: FeatureFlag::OpenWarpLaunchModal,

## Concepts
- feature flags
- OpenWarp launch modal

## Files
- `/Users/davec/Work/openwarp/app/src/features.rs`

_Importance: 3 · Confidence: 0.9_
