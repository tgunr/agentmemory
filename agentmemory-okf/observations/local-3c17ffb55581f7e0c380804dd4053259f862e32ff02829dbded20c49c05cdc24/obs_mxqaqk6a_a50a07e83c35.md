---
type: CommandRun
title: Search for design data attributes function
description: grep command executed on admin/admin-lib.php
resource: agentmemory://observation/obs_mxqaqk6a_a50a07e83c35
tags: ["PHP helper functions", "HTML data attributes", "Admin role authorization", "admin-lib.php", "commandrun"]
timestamp: 2026-12-16T15:39:43.138060+00:00
source: agentmemory
session_id: local-3c17ffb55581f7e0c380804dd4053259f862e32ff02829dbded20c49c05cdc24
importance: 5
confidence: 1
---
# Summary

The user searched for the implementation of design-related admin helper functions in `admin/admin-lib.php`. The results show how design records are converted into HTML data attributes and how selection checkboxes are rendered for administrative actions.

## Facts
- Function `cc_admin_design_data_attrs` generates HTML data attributes for design records.
- Data attributes include: id, name, path, rel_path, category, subdir, file, ext, and thumb.
- Function `cc_admin_design_checkbox` uses these attributes to render a selection checkbox for admins.
- Function `cc_admin_design_selection_script` loads `/admin/design-selection.js` and `/admin/reveal-in-finder.js`.
- All functions contain an `cc_admin_is_admin()` permission check.

## Concepts
- PHP helper functions
- HTML data attributes
- Admin role authorization
- admin-lib.php

## Files
- `admin/admin-lib.php`

_Importance: 5 · Confidence: 1_
