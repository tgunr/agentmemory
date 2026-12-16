---
type: Search
title: Search for CcAdminDesignSelection in edit-bar.js
description: Locating design selection logic and script loading
resource: agentmemory://observation/obs_mxooc6zn_945aa678c1ec
tags: ["dynamic script loading", "global window objects", "CcAdminDesignSelection", "search"]
timestamp: 2026-12-15T12:24:55.139762+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 3
confidence: 1
---
# Summary

The search identified how the design selection component is initialized and loaded via a script tag. This confirms that CcAdminDesignSelection is a global object provided by the external design-selection.js script.

## Facts
- Found 2 matches in site2/admin/edit-bar.js
- Line 107 checks for the existence of window.CcAdminDesignSelection
- Line 109 dynamically loads '/admin/design-selection.js'

## Concepts
- dynamic script loading
- global window objects
- CcAdminDesignSelection

## Files
- `site2/admin/edit-bar.js`

_Importance: 3 · Confidence: 1_
