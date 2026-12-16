---
type: FileRead
title: Read check-admin-lib.php lines 483-537
description: Inspecting admin design record and attribute helper functions
resource: agentmemory://observation/obs_mxooe72l_d41eb52148ef
tags: ["PHP admin library", "HTML data attributes", "Access control", "Data sanitization", "fileread"]
timestamp: 2026-12-15T12:26:28.557280+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 4
confidence: 1
---
# Summary

The agent read a segment of the admin library to understand how design items are structured and how their metadata is rendered into the DOM for administrative selection. This reveals the mechanism used by design-selection.js to identify and interact with design assets.

## Facts
- cc_admin_design_item_record() constructs a metadata array for design items including id, name, rel_path, and full path.
- cc_admin_design_data_attrs() generates HTML data attributes (data-cc-design-*) for design records, strictly restricted to admin users via cc_admin_is_admin().
- cc_admin_design_checkbox() renders a selection checkbox with data attributes for admin actions.
- The code documentation explicitly notes that 'path' must never reach HTML served to non-admins for security.

## Concepts
- PHP admin library
- HTML data attributes
- Access control
- Data sanitization

## Files
- `check-admin-lib.php`

_Importance: 4 · Confidence: 1_
