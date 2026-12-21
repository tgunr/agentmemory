---
type: Observation
title: Patched sanoid-syncoid-operations skill with ZFS triage and email delivery guidance
description: 3 skill_manage patches applied: 2 to the sanoid skill, 1 to references/alert-delivery.md
resource: agentmemory://observation/obs_mu2ti3nc_a35c9b55bc7a
tags: ["sanoid/syncoid snapshot management", "ZFS send receive delta sizing", "podman container dataset replication", "error-storm log triage", "himalaya email CLI SMTP delivery", "cron job regeneration", "observation"]
timestamp: 2026-09-15T15:19:25.881195+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 5
confidence: 1
---
# Summary

Three skill_manage patches successfully updated the sanoid-syncoid-operations skill and its alert-delivery reference with operational troubleshooting guidance. The content captures observed 2026-09-15 failure modes: log-error storm triage, podman container replication noise, stale syncoid blocks, delta-size pre-flight checks, and himalaya SMTP fallback behavior. This preserves hard-won operational knowledge in the skill for future agents.

## Facts
- All 3 patch operations returned success: true (operations_applied: 3).
- Added error-storm triage to the sanoid skill: rank per-log CRITICAL counts with find/grep/sort before treating a total headline as severity; a weekly "1.46M CRITICAL errors" is often one config problem multiplied by cron frequency × dataset count.
- Documented ephemeral container layers as the #1 storm generator: option_recursive = true on a pool holding container storage (e.g. [dpool] with dpool/podman) replicates every short-lived container-layer dataset. Observed 2026-09-15: 383 podman datasets → 1.2M errors/7d (82% of total), 1.2 GB log, ~4.5k fresh errors/day of "Cowardly refusing to destroy your existing target" and "could not find any snapshots to destroy"; zero data risk.
- Fix for container noise: add option_exclude-datasets = "dpool/podman/*" to the block, regenerate /etc/cron.d/syncoid-jobs, truncate the multi-GB log.
- Added dead destination_2 / stale source block cleanup: remove destination line when DNS errors repeat ("Name or service not known"); remove blocks for deleted datasets (alpha/root, alpha/save, beta/3cl) and update the monitor list since monitors show NO AUTOSNAPS forever otherwise.
- Added pre-flight delta-size check: read the zfs send -I baseline from the running command line or log INFO line; compare to zfs list -o avail on the target pool. Observed 2026-09-15: 540 GB delta (May 31 baseline) into 315 G free on data1; lzop shrinks wire, not pool-side footprint.
- Noted zfs receive -s keeps a resume token (zfs get receive_resume_token <target>), so a failed send resumes rather than restarts; killing syncoid with SIGTERM mid-send can leave partial-receive state needing --force.
- Added delivery-path ranking to references/alert-delivery.md: when himalaya message send "$(cat message.eml)" panics, try cat message.eml | himalaya template send (SMTP to real mailbox); non-zero rc may come from a cosmetic POST-SMTP Sent-copy failure "unexpected NO response: Folder doesn't exist" — verify inbox instead of treating as failure.

## Concepts
- sanoid/syncoid snapshot management
- ZFS send receive delta sizing
- podman container dataset replication
- error-storm log triage
- himalaya email CLI SMTP delivery
- cron job regeneration

## Files
- `references/alert-delivery.md`

_Importance: 5 · Confidence: 1_
