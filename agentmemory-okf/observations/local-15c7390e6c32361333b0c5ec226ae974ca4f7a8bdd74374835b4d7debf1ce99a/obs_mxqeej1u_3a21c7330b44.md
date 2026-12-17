---
type: Search
title: Search for reveal utility implementation
description: Grep reveal logic in admin/actions-popup.js
resource: agentmemory://observation/obs_mxqeej1u_3a21c7330b44
tags: ["reveal utility", "fallback mechanism", "API endpoint fallback", "reveal-in-finder", "search"]
timestamp: 2026-12-16T17:22:20.274490+00:00
source: agentmemory
session_id: local-15c7390e6c32361333b0c5ec226ae974ca4f7a8bdd74374835b4d7debf1ce99a
importance: 5
confidence: 1
---
# Summary

The user searched for the implementation details of the "Reveal in Finder" functionality within the admin actions popup. This reveals how the system detects available reveal utilities and falls back to a local loopback server if no window-based utility is found.

## Facts
- The reveal utility supports multiple interfaces: window.CcRevealInFinder.reveal, window.CCRevealInFinder, window.CCReveal.revealInFinder, window.CCReveal.reveal, and window.CCAdminReveal
- Fallback mechanism uses a local endpoint: http://127.0.0.1:8765/reveal
- REVEAL_ACTION_ID is defined as 'reveal-in-finder'
- The utility uses a custom header 'X-CC-Reveal: 1' for endpoint requests

## Concepts
- reveal utility
- fallback mechanism
- API endpoint fallback
- reveal-in-finder

## Files
- `admin/actions-popup.js`

_Importance: 5 · Confidence: 1_
