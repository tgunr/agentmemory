---
type: CommandRun
title: Verified gateway log after 09:01 restart; zero bluebubbles lines post-restart
description: Post_tool_call check of ~/.hermes/logs/gateway.log following a planned --replace gateway takeover
resource: agentmemory://observation/obs_mtbldgkx_f8bdfde02f98
tags: ["Hermes gateway lifecycle", "--replace takeover / graceful shutdown", "lifecycle ledger unclean exit detection", "BlueBubbles integration", "IMAP email adapter", "commandrun"]
timestamp: 2026-08-27T14:02:05.737162+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 6
confidence: 1
---
# Summary

Ran a log inspection to confirm the gateway restarted cleanly under a planned --replace takeover and that BlueBubbles did not reappear in the new log (expected 0 hits). The new gateway is up and the email adapter initialized, but the ledger records that the prior gateway died uncleanly, which is worth watching for recurrence.

## Facts
- Gateway restarted via planned --replace takeover: SIGTERM at 2026-08-27 09:01:41.614 logged as clean shutdown, new instance started 09:02:01.276.
- Previous gateway life (pid=7814, started_at 2026-08-27T13:46:58.632760+00:00) exited UNCLEANLY with no exit path ran — possible SIGKILL/OOM/VM death; last_heartbeat_at=2026-08-27T14:01:34.204327+00:00, last_mem=None, suspected_oom=False.
- Gateway control socket listening at /Users/davec/.hermes/gateway.sock; session storage at /Users/davec/.hermes/sessions.
- Agent budget max_iterations=150 (from agent.max_turns in config.yaml, or HERMES_MAX_ITERATIONS in .env, default 500); secret redaction ENABLED for tool output, logs, and chat responses.
- Email platform adapter initialized for davec@mac.com; IMAP connection test passed with 217 existing messages skipped.
- grep -ci bluebubbles on log lines after 09:01:41 returned 0 — no BlueBubbles mentions in new gateway log.

## Concepts
- Hermes gateway lifecycle
- --replace takeover / graceful shutdown
- lifecycle ledger unclean exit detection
- BlueBubbles integration
- IMAP email adapter

## Files
- `/Users/davec/.hermes/logs/gateway.log`

_Importance: 6 · Confidence: 1_
