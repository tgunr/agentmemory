---
type: Fact
title: # Add regression tests for admin selection and action

source: hermes
session_id
description: # Add regression tests for admin selection and action

source: hermes
session_id: local-fa13b3d5d4f55e065843b2008cec7c16f0a28f6aa138336018dd268f71024363
resource: hermes://session/local-fa13b3d5d4f55e
resource: agentmemory://memory/mem_mxq1mk6c_0b345ead299c
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_ec5b12ff"]
timestamp: 2026-12-16T11:24:33.658Z
source: agentmemory
strength: 7
---
# Content

# Add regression tests for admin selection and action

source: hermes
session_id: local-fa13b3d5d4f55e065843b2008cec7c16f0a28f6aa138336018dd268f71024363
resource: hermes://session/local-fa13b3d5d4f55e065843b2008cec7c16f0a28f6aa138336018dd268f71024363

# Conversation

- **Session ID:** `local-fa13b3d5d4f55e065843b2008cec7c16f0a28f6aa138336018dd268f71024363`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T21:12:08Z
- **Ended:** 2026-12-15T22:05:52Z
- **Messages:** 215
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_ec5b12ff`
- **Tokens:** 125381 in / 85619 out

---

### 👤 User — 2026-12-15T21:12:18Z

# Kanban task t_ec5b12ff: Add regression tests for admin selection and action

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_ec5b12ff

## Body
Goal: Add regression coverage for the admin selection UI and its action integration. Approach: Use the project's existing test framework and patterns; if none exists for this area, add the smallest maintainable test setup. Cover: (1) admin mode renders one selection box per cat-card inside cat-grid and non-admin mode renders none; (2) toggling boxes updates selection with stable item IDs and ignores unrelated items; (3) the admin action is disabled or a no-op with an empty selection; (4) with multiple selected cards, the action receives exactly those IDs; (5) deselected items are excluded; (6) failure preserves selection and success clears it according to the implemented UX. Prefer behavior-level queries using accessible label or role over brittle CSS selectors. Acceptance: new tests fail against the old behavior and pass with the fix; no existing tests regress.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_52487828 (completed 1m ago)
Wired the cat-card selection store into the admin actions popup (admin/actions-popup.js): CcAdminCatSelection is now a selection source alongside the designs store (first non-empty store wins), the popup subscribes to its onChange and the cc-cat-selection-change event, and actions now run once per selected item in selection order instead of for the first item only. Empty selection is a hard no-op, ids are re-resolved at click time so stale ids cannot reach a handler, and the selection is preserved after success or failure since the popup is the only status surface (failures name the failed items so the admin can retry). Verified in a real browser: two selected cards invoke the handler exactly twice with exactly those ids, deselection is excluded, zero selection cannot run, and the designs-page flow still resolves and reads unchanged. Deployed to /alpha/sites/cc/admin/actions-popup.js as www-data (the webroot is www-data-owned, so SMB writes are denied) and confirmed live: https://carltoncrafted.com/admin/actions-popup.js is byte-identical to the tested build.
_metadata_: `{"artifacts": ["/Users/davec/.hermes/kanban/attachments/t_52487828/actions-popup.js"], "changed_files": ["/alpha/sites/cc/admin/actions-popup.js (live, www-data:www-data 0644, 34043 bytes, md5 dfb715f1a70a7be9fd1d6f6166accb5f)"], "decisions": ["selectionStores() lists CcAdminCatSelection, CcAdminDesignSelection, CCSelection; resolveSelection() takes the first NON-EMPTY store, so a loaded-but-empty store (cat store on a category page, designs store on the landing grid) neither masks nor mixes into the other's ids.", "onAction now invokes action.run(item, selectionSnapshot) once per selected item in selection order instead of first-item-only; results are aggregated into one status line (success names the items, partial failure names the failed ones).", "Selection is PRESERVED after an action, success or failure: the popup is the only status surface, so clearing the selection would hide the success/failure message; on failure the admin retries with one click. This matches the pre-existing UX.", "onAction re-resolves the selection at click time, so a stale rendered snapshot can never reach a handler; empty selecti
