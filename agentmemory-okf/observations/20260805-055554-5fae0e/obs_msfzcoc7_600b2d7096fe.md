---
type: CommandRun
title: Inspect launchctl state and LaunchAgent plists for hermes webui
description: Checked loaded jobs and read ai.hermes.webui plus watchdog plists on macOS
resource: agentmemory://observation/obs_msfzcoc7_600b2d7096fe
tags: ["macOS LaunchAgents", "launchctl", "plist configuration", "KeepAlive / RunAtLoad supervision", "watchdog script cron via StartInterval", "service startup troubleshooting", "secrets in plist environment variables", "commandrun"]
timestamp: 2026-08-05T11:04:46.132557+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 6
confidence: 1
---
# Summary

The agent inspected macOS LaunchAgent configuration for the Hermes web UI by listing matching launchctl jobs and dumping both plists. launchctl shows the webui and watchdog jobs are not loaded while ai.hermes.gateway is running (and gitautocommit last exited 1), which explains why the web UI service depends on the watchdog script rather than being supervised. The plists reveal the runtime environment, port 8787, Python venv, log paths, and a plaintext web UI password stored in the plist file, which is a security concern.

## Facts
- launchctl list filtered for hermes/webui shows only two entries: com.davec.hermes.gitautocommit (status 1, not running) and ai.hermes.gateway (PID 84860, last exit -9).
- Neither ai.hermes.webui nor ai.hermes.webui-watchdog appears in the launchctl list output, so both appear unloaded/not running.
- ai.hermes.webui.plist defines Label ai.hermes.webui, RunAtLoad true, KeepAlive on Crashed or non-zero exit, ThrottleInterval 30, ExitTimeOut 60.
- ProgramArguments for the webui job: /Users/davec/.venv/bin/python3 /Users/davec/hermes-webui/bootstrap.py --no-browser, WorkingDirectory /Users/davec/hermes-webui.
- EnvironmentVariables set HERMES_HOME=/Users/davec/.hermes, HERMES_WEBUI_HOST=0.0.0.0, HERMES_WEBUI_PORT=8787, HERMES_WEBUI_PYTHON=/Users/davec/.venv/bin/python3, plus a HERMES_WEBUI_PASSWORD value that must be treated as a secret.
- Webui job logs to /Users/davec/.hermes/logs/webui.log and webui.error.log; LimitLoadToSessionType includes Aqua and Background; NumberOfFiles soft limit 4096.
- ai.hermes.webui-watchdog.plist runs /bin/bash /Users/davec/.hermes/scripts/webui-watchdog.sh every 300 seconds with RunAtLoad false, logging to webui-watchdog-stdout.log and webui-watchdog-stderr.log.
- Note conflict: the webui plist sets HERMES_WEBUI_HOST to 0.0.0.0 (all interfaces) while protected by a password env var.

## Concepts
- macOS LaunchAgents
- launchctl
- plist configuration
- KeepAlive / RunAtLoad supervision
- watchdog script cron via StartInterval
- service startup troubleshooting
- secrets in plist environment variables

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui-watchdog.plist`
- `/Users/davec/hermes-webui/bootstrap.py`
- `/Users/davec/.hermes/scripts/webui-watchdog.sh`
- `/Users/davec/.hermes/logs/webui.log`
- `/Users/davec/.hermes/logs/webui.error.log`
- `/Users/davec/.hermes/logs/webui-watchdog-stdout.log`
- `/Users/davec/.hermes/logs/webui-watchdog-stderr.log`

_Importance: 6 · Confidence: 1_
