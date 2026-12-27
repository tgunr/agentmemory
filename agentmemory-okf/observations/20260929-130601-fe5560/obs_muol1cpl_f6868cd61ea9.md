---
type: CommandRun
title: Checked host and gateway process identity
description: Python snippet ran hostname and ps to identify the machine and PID 75660 command
resource: agentmemory://observation/obs_muol1cpl_f6868cd61ea9
tags: ["hermes agent gateway process", "osascript JavaScript process launcher", "checkout vs installed release", "commandrun"]
timestamp: 2026-09-30T20:53:23.479079+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Executed a diagnostic Python snippet to determine the host and inspect the command line of PID 75660, checking whether the gateway runs from the checkout or an installed release. The output confirms the host is Mini.local and the gateway process is launched via osascript from the hermes-agent checkout, not a separate installed Python release.

## Facts
- Hostname is Mini.local
- PID 75660 runs /usr/bin/osascript -l JavaScript invoking /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes gateway
- Gateway uses --run-module hermes_cli.stderr_timestamp with error log at /Users/davec/.hermes/logs/gateway.error.log
- Hermes agent checkout lives at /Users/davec/.hermes/hermes-agent/

## Concepts
- hermes agent gateway process
- osascript JavaScript process launcher
- checkout vs installed release

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
