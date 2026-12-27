---
type: FileRead
title: Read tests/test_audit_old_updater_imports.py lines 200-240
description: Inspected audit-history test cases for malformed entrypoints, merge conflicts, and identical blobs
resource: agentmemory://observation/obs_mxm55ckl_1c6b035c7773
tags: ["audit_history", "AuditError fail-closed", "merge conflict recovery", "path-specific relative imports", "pytest parametrize", "identical blobs", "fileread"]
timestamp: 2026-12-13T17:52:10.725203+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

The developer inspected a portion of the audit-history test suite covering fail-closed behavior for malformed historical source, recovery of committed merge conflicts across both arms, and handling of identical blobs at different paths. These tests define expected behavior for the old-updater import audit, indicating active work on hardening that audit logic.

## Facts
- File is /Users/davec/.hermes/hermes-agent/tests/test_audit_old_updater_imports.py, lines 200-240
- Test asserts frozen stats mode == "history", history_ref == cutoff, and complete_history is True
- test_malformed_historical_entrypoint_fails_closed writes malformed Python (e.g. "def cmd_update(:") into forgotten.py, commits it, then replaces it and commits a repair; expects audit.audit_history() to raise AuditError matching "forgotten.py.*blob"
- test_committed_merge_conflict_audits_both_arms_and_records_recovery creates old.py with conflict markers importing "ours" vs "theirs" from hermes_constants, then fixes it; asserts both ("hermes_constants","ours") and ("hermes_constants","theirs") appear in surface.required, and some parse recovery mentions "old.py"
- test_identical_blobs_have_path_specific_relative_imports_and_seed_roles uses identical source with "from .constants import important" and "from hermes_constants import helper_only" placed in hermes_cli/unknown.py, hermes_cli/post_update.py, and pm/unknown.py

## Concepts
- audit_history
- AuditError fail-closed
- merge conflict recovery
- path-specific relative imports
- pytest parametrize
- identical blobs

## Files
- `/Users/davec/.hermes/hermes-agent/tests/test_audit_old_updater_imports.py`

_Importance: 5 · Confidence: 1_
