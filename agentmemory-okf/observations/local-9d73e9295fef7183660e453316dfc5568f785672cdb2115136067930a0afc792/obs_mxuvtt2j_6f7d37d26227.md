---
type: FileRead
title: Read amazon_access login.py sign-in module
description: Tool: read_file on Amazon access login script
resource: agentmemory://observation/obs_mxuvtt2j_6f7d37d26227
tags: ["Playwright browser automation", "Amazon authentication and MFA", "Cookie extraction to secret store", "Dependency injection for testability", "fileread"]
timestamp: 2026-12-19T20:41:11.275656+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The read_file tool loaded login.py, which implements Amazon's one-time interactive sign-in flow. A human performs password and MFA authentication in a headed browser while the agent only detects the signed-in state, extracts amazon.* cookies into the OS secret store, and discards the throwaway profile. External dependencies are injected for offline testability, and Playwright drives a persistent Chromium context.

## Facts
- File path: /home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/login.py
- Tool: read_file, duration 1399ms, status ok
- Implements one-time interactive sign-in per DESIGN.md section 5.1
- Human signs in with password and MFA in headed browser; agent never sees credentials
- Detects signed-in state, copies amazon.* cookies to OS secret store, deletes throwaway profile
- External dependencies injected: launch, monotonic, sleep for offline testability
- Uses Playwright sync API with persistent headed Chromium context
- Defines SIGNED_IN_SELECTORS, SIGN_IN_SELECTORS, CHALLENGE_SELECTORS DOM hooks
- DEFAULT_TIMEOUT_S = 600, POLL_SECONDS = 3.0
- Functions include is_signed_in, challenge_present, _playwright_launcher, _close_context

## Concepts
- Playwright browser automation
- Amazon authentication and MFA
- Cookie extraction to secret store
- Dependency injection for testability

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/login.py`

_Importance: 3 · Confidence: 1_
