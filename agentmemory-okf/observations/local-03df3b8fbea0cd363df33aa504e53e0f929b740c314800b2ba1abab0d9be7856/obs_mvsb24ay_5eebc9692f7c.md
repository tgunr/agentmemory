---
type: Observation
title: Loaded systemd-service-triage skill for unit crash and parking decisions
description: skill_view returned systemd-service-triage v1.0.0 (MIT, author systems), tagged systemd/linux/service/triage/permissions
resource: agentmemory://observation/obs_mvsb24ay_5eebc9692f7c
tags: ["systemd service triage", "systemd drop-in override.conf", "start-limit lockout and reset-failed", "dependency failure versus inactive dead", "Restart=always restart loop", "journalctl and systemctl show diagnostics", "daemon-reexec versus reboot", "observation"]
timestamp: 2026-10-28T16:04:50.117574+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 5
confidence: 1
---
# Summary

The agent loaded the systemd-service-triage skill via skill_view to guide diagnosis and handling of a crashing or parked systemd unit. The skill emphasizes reading real state (NRestarts, drop-ins, start-limit counters) rather than status summaries, and distinguishes dependency failures from genuine faults before repairing. Its guidance matters because mistaking a start-limit lockout or a failed static dependency for a broken service leads to wrong repairs.

## Facts
- Skill triggers: unit is failed, stuck in activating (auto-restart), or restarted thousands of times; a service will not start with a path or permission denied error; choosing between stop, disable and mask; deciding whether systemctl daemon-reexec is safe versus rebooting (references/daemon-reexec.md); or a restart that would drop live client sessions.
- Recommended state checks: systemctl is-enabled/is-active/is-failed X; systemctl show X -p NRestarts -p MainPID -p Restart -p RestartUSec; systemctl cat X for merged unit plus every drop-in in load order; journalctl -u X -n 30 --no-pager; ps -o pid,ppid,etimes,rss,args -p <MainPID>.
- Restart=always with RestartSec=3 turns any startup error into a permanent loop, and status shows only the last failure; NRestarts gives scale (millions means looping since boot) and should be quoted rather than calling the unit "starting".
- User-made configuration lives in <unit>.d/override.conf; edit the drop-in then run daemon-reload.
- A failed state after a start-limit trip is a lockout, not a live fault: systemd counts starts within StartLimitInterval then stops trying, so the unit stays failed indefinitely and plain systemctl start does nothing. Run systemctl reset-failed X before concluding the binary is broken, and read StartLimitBurst/StartLimitInterval from systemctl show X.
- result=dependency means the unit never started and is not the broken one; such a unit appears inactive (dead), easily confused with disabled or never configured, and its own journal only records Job N <unit>/start finished, result=dependency / Dependency failed for <unit>. Read the sibling that actually failed, repair or start it, then start the dependent; use systemctl --failed, journalctl -b -u <unit> --no-pager | tail -20, systemctl list-dependencies --reverse <dependency> | head, and systemctl start <failed-dependency> <dependent-unit>.
- Common culprit is a static boot-time helper that runs once, is not retried, and blocks boot-time configuration; e.g. udevadm settle on a host with a slow device scan fails and every unit After= it silently never runs, leaving a host up with no interfaces configured while its own journal shows only the dependency line. Check --failed before reading the dependent's config, paths, or permissions.
- The skill instructs confirming the service belongs on this machine before repairing anything.

## Concepts
- systemd service triage
- systemd drop-in override.conf
- start-limit lockout and reset-failed
- dependency failure versus inactive dead
- Restart=always restart loop
- journalctl and systemctl show diagnostics
- daemon-reexec versus reboot

## Files
- `references/daemon-reexec.md`

_Importance: 5 · Confidence: 1_
