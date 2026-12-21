---
type: FileRead
title: Read admin-lib.php selection helpers (lines 555–584)
description: Partial read of admin-lib.php covering selection checkbox, script loader, and category record helpers
resource: agentmemory://observation/obs_mxqadnnk_563ba2839c35
tags: ["admin-only UI gating", "shared selection store", "checkbox rendering helper", "category keyed selection", "HTML escaping with htmlspecialchars", "deferred script loading", "PHP admin library", "fileread"]
timestamp: 2026-12-16T15:29:41.120776+00:00
source: agentmemory
session_id: local-3c17ffb55581f7e0c380804dd4053259f862e32ff02829dbded20c49c05cdc24
importance: 2
confidence: 1
---
# Summary

Partial read of admin-lib.php inspected the admin-only selection UI helpers: the trailing design selection checkbox renderer, the selection script loader that gates on cc_admin_is_admin() and enqueues design-selection.js plus reveal-in-finder.js, and the beginning of cc_admin_cat_record for category-card selection. The comments establish that selection state is keyed by stable category name rather than DOM index and is entirely suppressed for non-admins.

## Facts
- File /Volumes/alpha/sites/cc/admin/admin-lib.php has 676 total lines and size 30813 bytes; read returned lines 555–584 (truncated, next offset 585).
- Lines 555–562: end of a function that renders an admin selection checkbox — a label with class "cc-admin-design-select" and aria-label "Select {name} for admin actions", wrapping an input with class "cc-admin-design-select-input", attribute data-cc-design-select, plus cc_admin_design_data_attrs($record), and a span "cc-admin-design-select-text" containing "Select".
- Name is resolved as $name = (string)($record['name'] ?? $record['label'] ?? $record['id']) and escaped with htmlspecialchars(..., ENT_QUOTES, 'UTF-8').
- Lines 564–570: cc_admin_design_selection_script() returns '' unless cc_admin_is_admin(); for admins it returns script tags for /admin/design-selection.js and /admin/reveal-in-finder.js, both with defer.
- Lines 572–578: comment documents that /designs/ landing page renders one <a class="cat-card"> per category inside .cat-grid; in admin mode each card gets a selection checkbox; selection is keyed by category name (manifest key and ?cat= link value) via shared store in /admin/cat-selection.js (CcAdminCatSelection), never by card index; non-admins receive no checkbox markup, no data attributes, and no script.
- Lines 579–584: cc_admin_cat_record($category, $count = null, $thumb = null) builds an array with 'id' => $name, 'name' => str_replace('_', ' ', $name), 'source' => 'category' (function continues past read window).

## Concepts
- admin-only UI gating
- shared selection store
- checkbox rendering helper
- category keyed selection
- HTML escaping with htmlspecialchars
- deferred script loading
- PHP admin library

## Files
- `/Volumes/alpha/sites/cc/admin/admin-lib.php`

_Importance: 2 · Confidence: 1_
