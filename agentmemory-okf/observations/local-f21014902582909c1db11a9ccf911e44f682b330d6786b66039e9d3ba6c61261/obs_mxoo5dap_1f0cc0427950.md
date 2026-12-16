---
type: file_edit
title: Implement design folder management logic
description: Centralizing design root and record handling for admin interface
resource: agentmemory://observation/obs_mxoo5dap_1f0cc0427950
tags: ["Single source of truth", "Data attributes", "Admin authorization", "File path resolution", "file_edit"]
timestamp: 2026-12-15T12:19:36.721659+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 7
confidence: 1
---
# Summary

The user is implementing a structured way to manage design files in the admin dashboard. This includes a single source of truth for the design root and a standardized record format for file metadata to ensure consistency between the UI and selection logic.

## Facts
- Established `cc_admin_designs_root()` using `CC_DESIGNS_ROOT` env var or a default path: `/beta/design/Laser/Panels/Categories`
- Implemented `cc_admin_design_item_record()` to standardize design file metadata (id, rel_path, absolute path, etc.)
- Created `cc_admin_design_data_attrs()` for injecting data attributes into HTML for admin-only selection
- The 'id' format is a unique composite key: "Category|subdir|file"
- Security constraint: Absolute paths must only be exposed to admin users

## Concepts
- Single source of truth
- Data attributes
- Admin authorization
- File path resolution

## Files
- `unspecified_path_in_input`

_Importance: 7 · Confidence: 1_
