---
type: CommandRun
title: Check stable_objects/stable_release and staged conftest _resolve_stable mock
description: Terminal grep of tg/main branch files plus git diff --cached on conftest.py
resource: agentmemory://observation/obs_mv2lyibj_2a77fa0242a2
tags: ["pytest conftest.py fixtures", "monkeypatch", "GitHub releases", "stable channel", "network mocking", "e2e tests", "commandrun"]
timestamp: 2026-10-10T16:27:56.859595+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the tg/main branch and working tree to determine whether the seed helper is named stable_objects or stable_release and whether conftest.py mocks _resolve_stable. Results show stable_objects exists at line 249 of _seed.py (no stable_release), conftest.py on tg/main lacks _resolve_stable, but a staged change adds exactly such a monkeypatch to prevent network calls when resolving "stable" GitHub releases. This indicates ongoing test-infrastructure work to mock stable-channel resolution offline.

## Facts
- tg/main branch tests/e2e/core/upgrade/network/_seed.py has def stable_objects at line 249 (default version "2099.1.1", build_id "c"*32); no def stable_release found
- tg/main branch tests/hermes_cli/conftest.py has no _resolve_stable reference
- Staged change to tests/hermes_cli/conftest.py adds monkeypatch.setattr(source_releases, "_resolve_stable", lambda ...) returning SourceTarget("stable", "stable", repository, branch="stable") near line 100
- Staged change comment: "stable reads GitHub releases directly; keep it off the network the same way."
- Command exit code 0, no error

## Concepts
- pytest conftest.py fixtures
- monkeypatch
- GitHub releases
- stable channel
- network mocking
- e2e tests

## Files
- `tests/e2e/core/upgrade/network/_seed.py`
- `tests/hermes_cli/conftest.py`

_Importance: 5 · Confidence: 1_
