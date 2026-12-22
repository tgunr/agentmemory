---
type: CommandRun
title: Inspected Hermes gateway config, .env, systemd unit, and listening ports
description: Diagnostic read of /home/davec/.hermes to check for api_server/port 8642 configuration
resource: agentmemory://observation/obs_mxuwlmms_3349da9a9de3
tags: ["Hermes Agent gateway", "systemd user service", "config.yaml", "environment file secrets", "listening ports / ss", "port 8642", "commandrun"]
timestamp: 2026-12-19T21:02:49.300680+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes Agent gateway configuration, environment file, systemd unit, and active listening sockets to locate any api_server or port 8642 setting. The config and unit definitions were confirmed, but no 8642/api_server entry appeared in config.yaml and the .env value was redacted. This helps determine where the gateway server port is actually configured.

## Facts
- /home/davec/.hermes/config.yaml contains gateway settings: media_delivery_allow_dirs: [], message_timestamps.enabled: false, multiplex_profiles: true, strict: false, trust_recent_files: true, trust_recent_files_seconds: 600, service_install_choice: install, and goals.max_turns: 20.
- grep for 8642, api_server, api-server, or apiserver in config.yaml returned no matches.
- /home/davec/.hermes/.env exists, is 26011 bytes, mode 600, owned by davec, dated Dec 16 10:48; its api_server value was redacted in output.
- systemd user unit /home/davec/.config/systemd/user/hermes-gateway.service runs the gateway via ExecStart with HERMES_HOME=/home/davec/.hermes and WorkingDirectory=/home/davec/.hermes; it has Restart=always, RestartSec=5, RestartForceExitStatus=75, SuccessExitStatus=75, RestartPreventExitStatus=78, KillMode=mixed, and TimeoutStopSec=210.
- Listening ports observed included 3306, 3113, 3111, 4000, 127.0.0.1:39131, 2049, 3004, 3003, 1305, 22, plus SMB (139/445) and DNS (53) on 10.1.1.1/10.1.2.1; output was truncated.

## Concepts
- Hermes Agent gateway
- systemd user service
- config.yaml
- environment file secrets
- listening ports / ss
- port 8642

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`
- `/home/davec/.config/systemd/user/hermes-gateway.service`

_Importance: 5 · Confidence: 1_
