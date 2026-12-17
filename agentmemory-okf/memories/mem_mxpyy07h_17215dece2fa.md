---
type: Fact
title: # Fix item display selection

source: hermes
session_id: local-3618ee2df2d05d009
description: # Fix item display selection

source: hermes
session_id: local-3618ee2df2d05d00973901442b44e41419c372b53bdcd5fd6b34f32d3abebb1e
resource: hermes://session/local-3618ee2df2d05d00973901442b44e41419c372b
resource: agentmemory://memory/mem_mxpyy07h_17215dece2fa
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_b6ff34c6"]
timestamp: 2026-12-16T10:09:50.725Z
source: agentmemory
strength: 7
---
# Content

# Fix item display selection

source: hermes
session_id: local-3618ee2df2d05d00973901442b44e41419c372b53bdcd5fd6b34f32d3abebb1e
resource: hermes://session/local-3618ee2df2d05d00973901442b44e41419c372b53bdcd5fd6b34f32d3abebb1e

# Conversation

- **Session ID:** `local-3618ee2df2d05d00973901442b44e41419c372b53bdcd5fd6b34f32d3abebb1e`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T22:00:30Z
- **Ended:** 2026-12-15T22:06:40Z
- **Messages:** 12
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_b6ff34c6`
- **Tokens:** 27453 in / 1956 out

---

### 👤 User — 2026-12-15T22:00:45Z

# Kanban task t_b6ff34c6: Fix item display selection

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_b6ff34c6

## Body
when in the admin mode each item in the class `cat-grid` (that is, each class `cat-card`) should have a selection box so that an admin action can can perform a function on the selection. This selection box should only appear if in the admin mode.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_4e3d8e60 (completed 1h ago)
In admin mode every cat-card in the /designs/ cat-grid now gets exactly one selection checkbox (accessible label "Select <category>", stable category-name id) backed by a new selection store, window.CcAdminCatSelection in admin/cat-selection.js with select/deselect/toggle/clear/onChange. Non-admin output is byte-identical to before (verified by diff). Deployed to carltoncrafted.com with backups at /tmp/*.bak-20261215144935 and verified live in both modes.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_4e3d8e60/admin-cat-selection.js", "/Users/davec/.hermes/kanban/attachments/t_4e3d8e60/admin-lib.php", "/Users/davec/.hermes/kanban/attachments/t_4e3d8e60/designs-index.php"], "changed_files": ["/alpha/sites/cc/designs/index.php", "/alpha/sites/cc/admin/admin-lib.php", "/alpha/sites/cc/admin/cat-selection.js (new)"], "decisions": ["Selection store is window.CcAdminCatSelection in a new admin/cat-selection.js, mirroring the existing design-selection.js family.", "Selection id = category name (manifest key + ?cat= value), never a card index.", "Checkbox renders inside each cat-card only when cc_admin_is_admin(); CSS is admin-gated too so visitor HTML is byte-identical.", "Re-render survival: MutationObserver on document.body (not the grid) re-applies store state; fixed after observing the grid missed a grid swap.", "Actions popup wiring deliberately left to child t_52487828, with the contract posted as a comment on it."], "findings": ["Clicking a checkbox or its label inside <a.cat-card> does not navigate; card body still does.", "Existing design-selection.js captures clicks in the capture phase and calls stopPropagation, which blocks the checkbox default toggle (real browser test: click did not check the box), though label clicks still work. New store only stops propagation, never preventDefault."], "tests_run": ["php -l on both PHP files (server): no syntax errors", "node --check admin-cat-selection.js: OK", "Sandboxed php -S + real browser: 15 cards -> exactly 15 checkboxes, one per card", "Real mouse clicks on cards 1 and 3 -> ids [Art_Nouveau, Biomorphic], correct checked flags, no navigation", "Grid swap and per-card re-render -> 2 checked restored from store", "clear() -> ids [] and 0 checked", "Visitor landing + category pages diff-identical to original output", "Live https://carltoncrafted.com/designs/: 200, 15 cards, 0 select markup for visitors", "Live admin render (sandboxed CC_ADMIN_* config/data/session): 15 checkboxes, 1 script tag, 0 PHP errors", "Layout: 3-column grid at 220px, card heights uniform 232px, no overflow or horizontal scroll"], "worker_session_id": "local-84ed7326f3873ad59166f9b14c8e8d5593fc7c7fff19d5402f6616c39eacc28e"}`

### t_52487828 (completed 49m ago)
Wired the cat-card selection store into the admin actions popup (admin/actions-popup.js): CcAdminCatSelection is now a
