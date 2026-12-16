---
type: discovery
title: Integration notes for Actions popup with reveal-in-Finder
description: Reviewing deployment details and contracts for the new admin popup feature
resource: agentmemory://observation/obs_mxoq3czv_55e714a3cdf1
tags: ["event-driven selection", "DOM singleton", "accessibility (A11y)", "integration contracts", "reveal-in-Finder", "discovery"]
timestamp: 2026-12-15T13:14:02.251920+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 6
confidence: 1
---
# Summary

The user examined the integration notes for the "Actions popup" task. This document details the deployment method, specific file changes, file hashes, and the technical contracts (event names and selection interfaces) used to integrate the popup with existing admin utilities.

## Facts
- Deployed 2026-12-15 to pve environment.
- Modified files: /admin/actions-popup.js, /admin/admin-lib.php, /designs/index.php, /admin/edit-bar.js.
- Deployment used apply_actions_popup.py to preserve concurrent edits.
- Popup uses window.CcAdminDesignSelection and emits cc:selectionchange events.
- Behavior: Top-anchored fixed bar below #cc-admin-bar; first action is "Reveal in Finder".
- Accessibility: role="dialog", aria-modal="false", polite live regions, focus management.

## Concepts
- event-driven selection
- DOM singleton
- accessibility (A11y)
- integration contracts
- reveal-in-Finder

## Files
- `/admin/actions-popup.js`
- `/admin/admin-lib.php`
- `/designs/index.php`
- `/admin/edit-bar.js`
- `/Users/davec/.hermes/kanban/attachments/t_5447eff8/INTEGRATION.md`

_Importance: 6 · Confidence: 1_
