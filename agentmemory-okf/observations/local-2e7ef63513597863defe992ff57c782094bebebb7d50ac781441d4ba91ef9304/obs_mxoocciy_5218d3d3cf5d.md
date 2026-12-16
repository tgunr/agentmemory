---
type: FileRead
title: Read admin edit bar script
description: Inspecting site2/admin/edit-bar.js
resource: agentmemory://observation/obs_mxoocciy_5218d3d3cf5d
tags: ["dynamic script injection", "HTML escaping", "admin UI", "DOM manipulation", "fileread"]
timestamp: 2026-12-15T12:25:02.314626+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 3
confidence: 1
---
# Summary

The tool read a portion of the admin edit bar JavaScript file. This reveals how the admin interface handles script injection for design selection and its HTML escaping mechanism.

## Facts
- File path: site2/admin/edit-bar.js
- The script dynamically injects a design selection script (/admin/design-selection.js) if window.CcAdminDesignSelection is not present.
- Includes an escapeHtml utility function for sanitization.
- The script handles admin bar insertion at the beginning of document.body.

## Concepts
- dynamic script injection
- HTML escaping
- admin UI
- DOM manipulation

## Files
- `site2/admin/edit-bar.js`

_Importance: 3 · Confidence: 1_
