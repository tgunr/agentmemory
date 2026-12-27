---
type: CommandRun
title: Diagnostic checks for Hermes agent environment and gateway config
description: Verified launchctl, ruamel.yaml, default profile providers, and gateway plist settings
resource: agentmemory://observation/obs_mta70jg3_eccd488f47fd
tags: ["launchd service management", "Hermes agent configuration", "ruamel.yaml", "gateway plist KeepAlive", "commandrun"]
timestamp: 2026-08-26T14:32:22.129088+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

Ran a batch of diagnostic checks against the Hermes agent setup. Confirmed ruamel.yaml dependency is present in the venv, inspected the default profile's cloud provider configuration (agentmemory active, openrouter commented), and verified the gateway launchd plist is configured to auto-start and stay alive. launchctl kickstart is available for service restarts if needed.

## Facts
- launchctl kickstart is available but requires a service-target argument (usage: launchctl kickstart [-k] [-p] <service-target>)
- Hermes venv at /Users/davec/.hermes/hermes-agent/.venv has ruamel.yaml installed successfully ("ruamel ok")
- Default profile config at ~/.hermes/profiles/default/config.yaml sets provider: agentmemory (line 83); openrouter provider entry is commented out (line 162)
- No kilocode or kilo-auto provider entries found in default profile config
- Gateway plist at ~/Library/LaunchAgents/ai.hermes.gateway.plist has KeepAlive: true and RunAtLoad: true
- Command approval was granted for potential stop/restart of hermes launchd service

## Concepts
- launchd service management
- Hermes agent configuration
- ruamel.yaml
- gateway plist KeepAlive

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 4 · Confidence: 1_
