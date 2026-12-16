---
type: file_edit
title: Ensure 'Reveal in Finder' is the first action
description: Patching actions-popup.js to prioritize REVEAL_ACTION_ID
resource: agentmemory://observation/obs_mxoo6ja8_9273a1f9d34c
tags: ["array unshift", "UI priority", "action registration", "file_edit"]
timestamp: 2026-12-15T12:20:31.136084+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The code was modified to ensure that the 'Reveal in Finder' action always appears at the top of the action list, even if other actions were registered prior to initialization. This prevents duplicate entries while enforcing UI priority.

## Facts
- Replaced direct registration of REVEAL_ACTION_ID with a conditional unshift.
- The new logic checks if the action already exists before unshifting it to the front of the array.
- Added a call to rebuildButtons() to reflect the change in the UI.

## Concepts
- array unshift
- UI priority
- action registration

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/actions-popup.js`

_Importance: 5 · Confidence: 1_
