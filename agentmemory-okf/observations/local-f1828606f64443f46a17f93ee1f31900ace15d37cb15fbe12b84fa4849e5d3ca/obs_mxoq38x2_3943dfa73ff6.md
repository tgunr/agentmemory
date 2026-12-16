---
type: discovery
title: Kanban Task Details: Action Popup
description: Reviewing requirements for admin mode design selection and actions popup
resource: agentmemory://observation/obs_mxoq38x2_3943dfa73ff6
tags: ["admin mode", "selection store", "CustomEvent", "PHP backend integration", "JavaScript shared state", "discovery"]
timestamp: 2026-12-15T13:13:56.966584+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 7
confidence: 1
---
# Summary

The user retrieved the details of a kanban task regarding the implementation of an admin-mode selection system. The task outlines the technical architecture for a shared selection store, event notifications, and the specific requirement for an actions popup that interacts with the local file system (Finder).

## Facts
- Task ID t_474a7ea3 requires an actions popup at the top of pages when admin mode is active and items from the designs folder are selected.
- First action: Display the first selected item in the Finder to its corresponding Designs folder.
- Shared state is managed via `/admin/design-selection.js` as `window.CcAdminDesignSelection`.
- Selection changes trigger `onChange` callbacks and a `CustomEvent('cc-design-selection-change', ...)`.
- Key backend functions: `cc_admin_design_item_record()`, `cc_admin_design_data_attrs()`, and `cc_admin_designs_root()` in `admin-lib.php`.
- Critical files involved: `/admin/design-selection.js`, `admin-lib.php`, `designs/index.php`, and `/admin/actions-popup.js`.

## Concepts
- admin mode
- selection store
- CustomEvent
- PHP backend integration
- JavaScript shared state

## Files
- `/admin/design-selection.js`
- `admin-lib.php`
- `designs/index.php`
- `/admin/actions-popup.js`

_Importance: 7 · Confidence: 1_
