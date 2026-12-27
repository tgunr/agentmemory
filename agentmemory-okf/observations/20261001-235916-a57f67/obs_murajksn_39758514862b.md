---
type: CommandRun
title: Hermes curator CLI help reviewed
description: Inspected curator subcommands and behavior with a terminal help command
resource: agentmemory://observation/obs_murajksn_39758514862b
tags: ["Hermes curator", "skill curation", "auxiliary-model background task", "skill archiving and rollback ledger", "CLI subcommand structure", "commandrun"]
timestamp: 2026-10-02T18:22:56.516186+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

The terminal command successfully displayed the Hermes curator CLI help. This reveals the curator's skill-management workflow, safety guarantees, and available operations, which is useful for understanding how agent-created skills are maintained and recovered.

## Facts
- Ran `hermes curator --help` and captured the first 40 lines of output; exit code was 0.
- The curator is an auxiliary-model background task that periodically reviews agent-created skills, prunes stale ones, consolidates overlaps, and archives obsolete skills.
- Bundled and hub-installed skills are never touched; archives are recoverable, and auto-deletion never happens.
- Subcommands include status, usage, run, pause, resume, pin, unpin, list-unmanaged, adopt, restore, list-archived, archive, prune, backup, rollback, ledger, and purge.
- `prune` bulk-archives curator-managed skills idle for at least N days, defaulting to curator.archive_after_days; `purge` deletes archived skills older than curator.archive_ttl_days but is explicit only and never automatic, recorded in the ledger.
- `backup` takes a manual tar.gz snapshot of ~/.hermes/skills/; the curator also does this automatically before every real run.
- `ledger` lists the per-mutation skill audit ledger for all actors: curator, agent, and user.
- `rollback` can restore ~/.hermes/skills/ from a curator snapshot or a single mutation by ledger entry id.

## Concepts
- Hermes curator
- skill curation
- auxiliary-model background task
- skill archiving and rollback ledger
- CLI subcommand structure

## Files
- `~/.hermes/skills/`

_Importance: 2 · Confidence: 1_
