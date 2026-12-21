---
type: file_edit
title: Updated SIGNED_IN_SELECTORS in amazon-access login.py
description: Replaced nav-link-accountList selector with href-based sign-out selector
resource: agentmemory://observation/obs_mxux5jwo_7a4a1c6f513b
tags: ["DOM selectors", "login state detection", "amazon-access integration", "file_edit"]
timestamp: 2026-12-19T21:18:18.888386+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A patch operation updated the SIGNED_IN_SELECTORS in the Amazon access login script, swapping an account-list aria-label selector for an href-based sign-out anchor selector. The change reflects a DOM structure update for detecting signed-in state and passed linting successfully.

## Facts
- Tool: patch, status: ok, duration: 1096ms
- File modified: /home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/login.py
- Changed SIGNED_IN_SELECTORS tuple, replacing "#nav-link-accountList[aria-label*='Account']" with "a[href*='sign-out']"
- Lint status: ok, no errors

## Concepts
- DOM selectors
- login state detection
- amazon-access integration

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/login.py`

_Importance: 5 · Confidence: 1_
