---
type: decision
title: Design Selection Architecture Contract
description: Technical specification for selection-checkbox foundation and shared store
resource: agentmemory://observation/obs_mxoocu1x_e8ae8a48fab9
tags: ["Shared state management", "CustomEvents", "Admin design selection", "Design selection-checkbox foundation", "decision"]
timestamp: 2026-12-15T12:25:25.029465+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 7
confidence: 1
---
# Summary

Defined the technical contract for the selection-checkbox foundation, including the JS shared store API and PHP server-side helpers. This provides the basis for upcoming actions popup and Finder utility implementations.

## Facts
- Shared store resides in `/admin/design-selection.js` via `window.CcAdminDesignSelection`
- Store methods: `getSelected()`, `getSelectedIds()`, `first()`, `has(id)`, `select(record)`, `deselect(id)`, `toggle(record)`, `clear()`, `setAdminMode(on)`, `onChange(fn)`
- Change notification via `onChange` callbacks and `CustomEvent('cc-design-selection-change')`
- Store record schema: `{id, name, source, category, subdir, file, ext, relPath, path, thumb}`
- Server-side implementation in `admin-lib.php` includes `cc_admin_design_item_record()`, `cc_admin_design_data_attrs()`, and `cc_admin_design_checkbox($rec)`
- The `path` field uses `cc_designs_root()` while `relPath` maps to Mac-mounts

## Concepts
- Shared state management
- CustomEvents
- Admin design selection
- Design selection-checkbox foundation

## Files
- `/admin/design-selection.js`
- `admin-lib.php`
- `designs/index.php`
- `admin/designs-paths.php`

_Importance: 7 · Confidence: 1_
