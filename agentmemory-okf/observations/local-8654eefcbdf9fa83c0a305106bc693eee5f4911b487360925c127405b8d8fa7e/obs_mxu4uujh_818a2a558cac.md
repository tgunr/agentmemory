---
type: CommandRun
title: Inspected guard and peer/identity logic in pickup.py
description: reminders-kanban plugin workflow authorization
resource: agentmemory://observation/obs_mxu4uujh_818a2a558cac
tags: ["guard function authorization", "peer identity pairing", "install/mac validation", "Refusal exceptions", "pickup workflow", "commandrun"]
timestamp: 2026-12-19T08:06:10.205455+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Ran grep on pickup.py to understand pickup work authorization. The guard function enforces peer pairing rules, verifies source identity against a pickup_guard digest table, and refuses operations on other MACs or previously owned digests. Related install_guard and state functions validate install/mac ownership and reject changes once a pair is established.

## Facts
- guard(db, owner, source=None) at reminders_kanban/workflow/pickup.py lines 202-215 requires authority for new pickup work and returns current generation.
- guard raises Refusal("switch_pending") if current pending, Refusal("pickup_on_other_mac") if peer owner != me, and Refusal("previously_owned") if source digest exists in pickup_guard table.
- install_guard(db, digests) at line 197 comments that the pair is permanent and digests must never be forgotten.
- Peer/identity validation expects exactly {"install", "mac"} keys; install is a UUID, mac must be non-empty printable string <= 256 bytes.
- Other Refusals include "ambiguous_install"/"setup_required", "install_changed"/"setup_required", "paired_power_required", "paired_settings_required", and "wrong_install" when ownership install != Links(home).owner_id().
- ISSUER_MAY_REPLY at line 17 = {"switch_pending", "pickup_on_other_mac"}.

## Concepts
- guard function authorization
- peer identity pairing
- install/mac validation
- Refusal exceptions
- pickup workflow

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/workflow/pickup.py`

_Importance: 5 · Confidence: 1_
