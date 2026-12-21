---
type: CommandRun
title: Inspected Hermes gateway launchd agent and auth audit
description: Read LaunchAgent plist and dashboard_auth audit source to understand restart and token handling
resource: agentmemory://observation/obs_mvwrfvba_edec47725a8d
tags: ["launchd LaunchAgent", "Hermes gateway", "process supervision", "exit code handling", "auth token redaction", "commandrun"]
timestamp: 2026-10-31T18:54:30.212209+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 7
confidence: 1
---
# Summary

Inspection showed the Hermes gateway runs as a launchd LaunchAgent through an osascript JavaScript wrapper, with supervised environment and throttled restart behavior. The auth audit source confirms token-like fields are stripped before serialization. This matters for diagnosing gateway restarts, exit codes, and auth token handling.

## Facts
- The ai.hermes.gateway LaunchAgent runs an osascript JavaScript wrapper that executes /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes --run-module hermes_cli.stderr_timestamp --error-log /Users/davec/.hermes/logs/gateway.error.log -- /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes gateway run --external-supervisor.
- The plist sets WorkingDirectory to /Users/davec/.hermes, HERMES_HOME to /Users/davec/.hermes, HERMES_SUPERVISED_CHILD to 1, RunAtLoad to true, KeepAlive SuccessfulExit to false, and ThrottleInterval to 30.
- Plist comments state a clean stop exits 0, including gateway EX_CONFIG 78 mapped to 0, so launchd cannot honor RestartPreventExitStatus and KeepAlive with SuccessfulExit false avoids respawning token collisions; exit 75 and crashes still relaunch.
- ThrottleInterval raises launchd default 10s minimum respawn interval to 30s; the per-user gui launchd domain clamps ExitTimeOut to 60s regardless of written value, and the gateway reads the live value at boot and fits its signal-driven drain inside it via gateway.restart.read_launchd_exit_timeout_s.
- The auth audit file /Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/audit.py states token-like fields are stripped before serialization so refresh tokens and JWTs never leak; it lists access_token, refresh_token, code, and code_verifier as fields to strip.
- The command output was truncated after the auth grep results.

## Concepts
- launchd LaunchAgent
- Hermes gateway
- process supervision
- exit code handling
- auth token redaction

## Files
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/audit.py`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 7 · Confidence: 1_
