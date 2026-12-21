---
type: FileRead
title: Read adopt_session_lineage_from in state portability module
description: Profile bot stranded-session healing via donor database lineage adoption
resource: agentmemory://observation/obs_mvxva1lt_2657ab750e0f
tags: ["session lineage adoption", "state portability", "stranded bot session recovery", "idempotent session import", "archived message state", "divergence guard", "donor retirement", "TOCTOU close-out", "fileread"]
timestamp: 2026-11-01T13:29:43.062450+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 7
confidence: 1
---
# Summary

The code reads session lineage from a donor state store and imports it into the current profile so routed sessions can find their conversation. It protects against partial adoption and divergence by skipping existing ids, keeping inactive/compaction-archived rows, and only retiring donor segments after a complete adoption. The donor is archived rather than deleted, making the migration reversible only in the sense that resurrection is deliberately blocked.

## Facts
- File /Users/davec/.hermes/hermes-agent/hermes_state_portability.py contains adopt_session_lineage_from(donor_db, session_id, retire_donor=True).
- The method composes donor_db.export_session_lineage(session_id, include_inactive=True) with self.import_sessions; runtime fields are reset and already-present ids are skipped, making adoption idempotent.
- Every message row is carried with its archived state, so compaction-archived turns remain visible here but stay out of model context.
- A divergence guard compares donor and local message counts per segment; if the donor has more messages, it logs a warning and refuses to retire the donor while still importing.
- On complete adoption with retire_donor and no divergence, donor rows are archived rather than deleted with end_reason='adopted_by_profile'; the retired donor is not in the recoverable set so resurrection cannot undo the adoption.
- The return value includes the import_sessions result plus adopted and donor_retired; donor_retired is True only when every segment retired, and incomplete adoption logs imported, skipped, segment count, and errors.
- The helper _retire_donor_segment archives one adopted donor segment and returns False when skipped or failed; its docstring references a TOCTOU close-out, though the observed text is truncated.
- The implementation addresses routing mismatches where profile backend received RPCs but had no such session, and references issues #93091 and #93296.

## Concepts
- session lineage adoption
- state portability
- stranded bot session recovery
- idempotent session import
- archived message state
- divergence guard
- donor retirement
- TOCTOU close-out

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_portability.py`

_Importance: 7 · Confidence: 1_
