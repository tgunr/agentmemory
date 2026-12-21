---
type: FileRead
title: Unified profile launch routing for dashboard in hermes_cli/main.py
description: Read lines 12000-12069 of hermes_cli/main.py (offset 12000, limit 95)
resource: agentmemory://observation/obs_mtf7wma7_aa48bde5fd09
tags: ["dashboard profile routing", "re-exec process launch", "HERMES_HOME", "hermes_cli", "machine dashboard", "per-profile isolation", "fileread"]
timestamp: 2026-08-30T02:56:09.675791+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A read of hermes_cli/main.py revealed the logic that unifies dashboard launches across profiles. The code routes named-profile dashboard starts to a single machine dashboard while preserving --isolated per-profile behavior and avoiding profile-home re-injection during re-exec.

## Facts
- Dashboard is a machine management surface using per-request ?profile= scoping so one dashboard can read/write any profile; single machine dashboard preferred over per-profile dashboards to avoid port collisions, extra processes, and confusion about which dashboard is active.
- When a named profile (not default/custom) launches the dashboard and --isolated/--open-profile are absent and HERMES_DESKTOP is not 1, the code redirects to the machine dashboard at http://host:port/?profile=name; if already listening it opens the browser and exits 0.
- If not listening it re-execs via sys.executable -m hermes_cli.main -p default, passing "serve" when _headless_backend else "dashboard", plus port, host, and --open-profile; optional flags include --ssh-owner-nonce, --ssh-session-token-file, --no-open, --insecure, and --skip-build.
- Re-exec preserves the lean serve path so a named-profile serve does not silently rebuild the UI as dashboard.
- Uses build_subprocess_env(scrub_secrets=False, inherit_profile_home=False) and pins the child HERMES_HOME to the machine root so _apply_profile_override cannot re-route through the sticky active_profile file.

## Concepts
- dashboard profile routing
- re-exec process launch
- HERMES_HOME
- hermes_cli
- machine dashboard
- per-profile isolation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 5 · Confidence: 1_
