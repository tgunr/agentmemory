---
type: discovery
title: Investigation: RuntimeStoreError mapping and adopt_session_lineage
description: Terminal grep in ~/.hermes/hermes-agent to trace refusal error naming, lineage adoption, and upstream session_controls conflict
resource: agentmemory://observation/obs_mxhr55sc_cd533704cbaf
tags: ["RuntimeStoreError", "AuthorityRefusal", "hermes_state_runtime", "persistence.core.errors", "adopt_session_lineage", "lineage_adoption", "session_controls", "MERGE_HEAD", "discovery"]
timestamp: 2026-12-10T16:09:02.604310+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The agent ran a grep across the Hermes agent repo to understand how storage refusals are named as RuntimeStoreError and to locate the adopt_session_lineage primitive, while checking the MERGE_HEAD version of gateway/session_controls.py for an integration or merge investigation. Findings show the refusal taxonomy and lineage adoption function, with some test constraints and one truncated result. This matters for resolving inconsistencies between current and upstream refusal handling.

## Facts
- RuntimeStoreError is the refusal error name used for storage contract refusals; it maps multiple exception types (AuthorityRefusal, FenceStale, UnknownExecution) to the text "RuntimeStoreError".
- gateway/session_teammate_waits.py:12 imports AuthorityRefusal as RuntimeStoreError from persistence.core.errors.
- storage_user_copy.py:103 defines _STORE_REFUSAL_NAME = "RuntimeStoreError" and its docstring explains the class name shown for exc is RuntimeStoreError for the storage contract's own refusal.
- Upstream (MERGE_HEAD) gateway/session_controls.py line 15 imports RuntimeStoreError from hermes_state_runtime and line 22 defines _refusal_data(exc: RuntimeStoreError).
- lineage_adoption.py:35 defines adopt_session_lineage(store, donor, session_id: str, *, retire_donor: bool = True) -> dict[str, Any].
- tests/contracts/core/test_spine_smoke.py:223 asserts persistence and errors modules do not have RuntimeStoreError, suggesting the error is not expected in those modules.
- test_refusal_error_text.py maps AuthorityRefusal("session_busy", field="turn"), FenceStale(STALE_EPOCH, "runtime_epoch", "singleton"), and UnknownExecution("session", "s1") to "RuntimeStoreError"; test_cron_refusal_text.py expects 'RuntimeStoreError: not_found'.
- Tool output was truncated after the upstream session_controls grep, so the full upstream refusal-data code was not visible.

## Concepts
- RuntimeStoreError
- AuthorityRefusal
- hermes_state_runtime
- persistence.core.errors
- adopt_session_lineage
- lineage_adoption
- session_controls
- MERGE_HEAD

## Files
- `~/.hermes/hermes-agent/gateway/session_teammate_waits.py`
- `~/.hermes/hermes-agent/storage_user_copy.py`
- `~/.hermes/hermes-agent/lineage_adoption.py`
- `~/.hermes/hermes-agent/gateway/session_controls.py`
- `~/.hermes/hermes-agent/tests/gateway/test_refusal_error_text.py`
- `~/.hermes/hermes-agent/tests/contracts/core/test_spine_smoke.py`

_Importance: 5 · Confidence: 1_
