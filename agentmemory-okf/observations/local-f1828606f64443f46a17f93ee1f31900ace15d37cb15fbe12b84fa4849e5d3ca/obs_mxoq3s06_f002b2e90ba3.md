---
type: FileRead
title: Read apply_actions_popup.py
description: Inspecting the idempotency script for admin actions popup installation
resource: agentmemory://observation/obs_mxoq3s06_f002b2e90ba3
tags: ["idempotent installation", "PHP patching", "admin UI integration", "SHA256 file verification", "fileread"]
timestamp: 2026-12-15T13:14:21.702529+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 5
confidence: 1
---
# Summary

The user inspected the contents of the installation script `apply_actions_popup.py`. This script automates the deployment of an admin UI feature by patching multiple PHP and JS files across a web root.

## Facts
- The script `apply_actions_popup.py` is used to idempotently install an admin actions popup into a `carltoncrafted.com` docroot.
- It performs four main tasks: copying `actions-popup.js`, appending `cc_admin_actions_popup()` to `admin-lib.php`, inserting the popup call into PHP pages, and patching `edit-bar.js`.
- The script uses SHA256 hashing to check for file changes before writing.
- Integration requires running this last in the `t_474a7ea3` integration pass.

## Concepts
- idempotent installation
- PHP patching
- admin UI integration
- SHA256 file verification

## Files
- `/Users/davec/.hermes/kanban/attachments/t_5447eff8/apply_actions_popup.py`

_Importance: 5 · Confidence: 1_
