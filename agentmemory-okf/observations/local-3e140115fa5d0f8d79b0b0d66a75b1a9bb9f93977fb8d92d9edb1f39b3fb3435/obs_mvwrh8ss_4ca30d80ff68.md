---
type: CommandRun
title: Read Hermes CLI sidebar profile scope tests
description: Inspected test_profiles_sidebar_scope.py and conftest.py fixtures via terminal
resource: agentmemory://observation/obs_mvwrh8ss_4ca30d80ff68
tags: ["pytest fixtures", "FastAPI TestClient", "profile scope isolation", "sidebar endpoint caching", "hermes_cli web routers", "commandrun"]
timestamp: 2026-10-31T18:55:34.343711+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to read the sidebar profile scope test file and search for client fixtures in conftest.py. The test file documents that sidebar endpoints must answer to one scope for all three slices when multiple profiles exist, referencing bugs where profile isolation failed. The conftest grep produced no output, indicating client fixtures are defined elsewhere or not present in that path.

## Facts
- Test file ~/.hermes/hermes-agent/tests/hermes_cli/test_profiles_sidebar_scope.py tests sidebar profile scope across two endpoints: /api/profiles/sessions/sidebar and /api/profiles/projects/tree
- Bugs #65710, #42651, #70629 involved cron and messaging ignoring sidebar scope, causing one profile to show another profile's Telegram threads and cronjobs
- Fixture _uncached_sidebar_endpoints monkeypatches _SIDEBAR_CACHE_TTL_SECONDS to 0.0 to keep sidebar endpoint requests cold
- Fixture profiles_on_disk creates isolated default and worker profile homes each with config.yaml and state.db under get_hermes_home()/profiles
- Fixture client builds a starlette TestClient with _SESSION_HEADER_NAME set to _SESSION_TOKEN; grep of conftest.py returned no client/auth_client fixture definitions
- /api/profiles/projects/tree must build each profile's tree from that profile's own state.db and projects.db and return ids that can coexist in one list

## Concepts
- pytest fixtures
- FastAPI TestClient
- profile scope isolation
- sidebar endpoint caching
- hermes_cli web routers

## Files
- `~/.hermes/hermes-agent/tests/hermes_cli/test_profiles_sidebar_scope.py`
- `~/.hermes/hermes-agent/tests/hermes_cli/conftest.py`

_Importance: 5 · Confidence: 1_
