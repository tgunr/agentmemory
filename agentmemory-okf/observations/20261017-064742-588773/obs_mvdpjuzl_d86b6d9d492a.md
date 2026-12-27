---
type: CommandRun
title: Inspected syncoid-runner cleanup block on Proxmox host
description: SSH grep/awk into /usr/local/bin/syncoid-runner on pve.root to map retention cleanup logic
resource: agentmemory://observation/obs_mvdpjuzl_d86b6d9d492a
tags: ["ZFS snapshot retention", "syncoid runner script", "retention policy parsing (parse_retention)", "snapshot cleanup (cleanup_snapshots with dry_run and is_remote flags)", "Proxmox remote script inspection via SSH", "commandrun"]
timestamp: 2026-10-18T10:53:59.836761+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Ran a remote SSH grep/awk against syncoid-runner on the Proxmox host to understand how retention-based snapshot cleanup works. The cleanup is driven by per-dataset templates with retention_local/retention_remote, and orphan cleanup remains unimplemented (TODO). This clarifies current snapshot cleanup behavior and any gaps worth addressing.

## Facts
- Script under inspection: /usr/local/bin/syncoid-runner on host pve.root (Proxmox), accessed via ssh pve.root
- Cleanup block iterates config.datasets, looks up each ds['template'] in config.templates, reads template keys retention_local and retention_remote
- Local cleanup calls cleanup_snapshots(ds['source'], parse_retention(local_retention), dry_run=args.dry_run); remote cleanup only runs if remote_retention is set and destination contains ':' and calls cleanup_snapshots(ds['destination'], remote_policies, is_remote=True, dry_run=args.dry_run)
- Orphaned file cleanup is NOT implemented: cleanup_orphaned_files is commented out with TODO comment inside the cleanup block
- Cleanup block ends with print_message(colored("Snapshot cleanup completed", "green")) and return; grep found return statements at lines 57, 76, 88, 93, 97, 106, 115, 141, 179, 181, 238, 266, 268, 273, 293, 296, 300, 304, 330, 332

## Concepts
- ZFS snapshot retention
- syncoid runner script
- retention policy parsing (parse_retention)
- snapshot cleanup (cleanup_snapshots with dry_run and is_remote flags)
- Proxmox remote script inspection via SSH

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 4 · Confidence: 1_
