---
type: CommandRun
title: Inspected session persistence tests in amazon-access
description: Ran sed/grep on tests/test_session.py and tests/test_secrets.py
resource: agentmemory://observation/obs_mxuefi6d_6204bf388030
tags: ["in-memory test backend", "session persistence", "pytest fixtures", "mock backend", "commandrun"]
timestamp: 2026-12-19T12:34:10.501934+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 3
confidence: 1
---
# Summary

The terminal command inspected session persistence tests in the amazon-access package, revealing an in-memory MockBackend test double used with KeychainSecretStore and SessionStore. Tests verify cookie save/load roundtrips, missing-session exceptions, and domain-based cookie filtering, using a controllable Clock fixture. This establishes the testing pattern for session persistence against an in-memory secret backend.

## Facts
- Command executed in /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access
- tests/test_session.py line 18 defines MockBackend with get/set/delete/list_accounts methods using a dict keyed by (service, account)
- tests/test_secrets.py line 21 also defines a MockBackend class
- SessionStore wraps KeychainSecretStore(backend) with an optional clock parameter for testing
- Clock fixture starts at 2026-12-19 12:00 UTC and supports advancing time via timedelta
- COOKIES fixture contains session-id and at-acbus cookies for domain .amazon.com
- Tests cover save/load roundtrip, SessionNotFound on empty store, and dropping non-amazon cookies
- Backend stores keys "session.cookies" and "session.meta" under service "hermes-amazon"

## Concepts
- in-memory test backend
- session persistence
- pytest fixtures
- mock backend

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/tests/test_session.py`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/tests/test_secrets.py`

_Importance: 3 · Confidence: 1_
