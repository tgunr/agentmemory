---
type: CommandRun
title: Git diff shows test helper migration from R2 stable builds to GitHub releases
description: Compared commit 158cd52 across test seed/conftest/integration files
resource: agentmemory://observation/obs_mv2lyeoo_270a75121dd1
tags: ["GitHub releases", "test fixtures", "R2 channel builds", "monkeypatching", "Git tag", "commandrun"]
timestamp: 2026-10-10T16:27:52.149534+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

A git diff revealed that test infrastructure was rewritten to replace an R2-based stable release fixture (stable_objects) with a GitHub-release-based fixture (stable_release). The new helper creates a Git tag and returns canonical JSON for GitHub release API endpoints, with monkeypatching to route stable subscriptions to the published GitHub release instead of R2. This matters because it shifts how upgrade tests simulate stable channel resolution from object storage to GitHub releases.

## Facts
- Command ran: git show 158cd52a6bc6747668e3b4039db9ecff08853b79 on three test files, filtering diff lines
- Removed function: stable_objects(commit, version, build_id, repository) simulating R2-pinned stable channel builds
- Added function: stable_release(inst, commit, tag, draft, prerelease, api_commit) simulating GitHub release tag and API objects
- Old behavior pinned stable release via releases/channel-builds/ prefix and channel record JSON
- New behavior creates Git tag via I.git("tag", "-f", tag, commit) and returns release/latest, releases/tags/{tag}, commits/{tag} API responses
- Comment indicates stable reads GitHub releases directly and is kept off the network via monkeypatching _resolve_stable
- Affected files: tests/e2e/core/upgrade/network/_seed.py, tests/hermes_cli/conftest.py, tests/hermes_cli/test_source_channel_integration.py

## Concepts
- GitHub releases
- test fixtures
- R2 channel builds
- monkeypatching
- Git tag

## Files
- `tests/e2e/core/upgrade/network/_seed.py`
- `tests/hermes_cli/conftest.py`
- `tests/hermes_cli/test_source_channel_integration.py`

_Importance: 5 · Confidence: 1_
