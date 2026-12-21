---
type: CommandRun
title: Inspected syncoid-runner snapshot retention logic
description: Remote read of /usr/local/bin/syncoid-runner lines 183-232 via ssh pve.root
resource: agentmemory://observation/obs_mw0qcdz0_d33783b815be
tags: ["ZFS snapshot retention", "syncoid", "sanoid autosnap retention", "dry-run deletion logic", "timestamp parsing", "commandrun"]
timestamp: 2026-11-03T13:34:52.856121+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The agent inspected a remote syncoid-runner script to understand how ZFS snapshot retention deletes old snapshots. The logic separates syncoid snapshots from sanoid-managed snapshots and keeps the newest snapshots per retention window, with dry-run reporting before deletion.

## Facts
- Command ran ssh pve.root to print lines 183-232 of /usr/local/bin/syncoid-runner; exit code 0.
- Snippet parses result.stdout lines split on tab into snapshot name and creation timestamp, collecting all snapshots unless only_syncoid is true, in which case names without @syncoid_ are skipped to protect sanoid autosnap retention and replication anchors.
- Creation timestamps are parsed with three formats: %c, %a %b %d %H:%M %Y, and %Y-%m-%d %H:%M:%S; parse failures print an error and skip the snapshot.
- Retention policies are evaluated as duration_value, duration_unit, and keep_count; duration_seconds uses FREQUENCY_MULTIPLIERS, and snapshots within each retention window are considered only if not already kept or marked for deletion.
- Within each retention window, snapshots are sorted newest first; the newest keep_count are added to kept and the remainder to to_delete.
- In dry_run mode the script lists snapshots that would be deleted or reports none; otherwise it begins a deletion loop over to_delete, but the supplied output truncates at the loop header so the actual delete command is not shown.

## Concepts
- ZFS snapshot retention
- syncoid
- sanoid autosnap retention
- dry-run deletion logic
- timestamp parsing

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 5 · Confidence: 1_
