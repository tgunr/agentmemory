---
type: CommandRun
title: Checked VOIPMS configuration and scripts
description: Searched env vars, config files, and listed voipms-sms scripts directory
resource: agentmemory://observation/obs_mxemh8bf_fd295b389ad3
tags: ["VOIPMS SMS integration", "environment variable configuration", "Hermes skills directory structure", "commandrun"]
timestamp: 2026-12-08T11:35:09.147711+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A terminal command checked for VOIPMS configuration across environment variables, Hermes config files, and shell config files, finding none. It then listed the voipms-sms scripts directory, which contains get_sms.py and send_sms.py. This confirms the SMS scripts exist but no VOIPMS credentials or settings are currently configured in the environment.

## Facts
- Command ran: env | grep -i voipms; grep -ril VOIPMS in ~/.hermes/.env, ~/.hermes/config.yaml, ~/.zshrc, ~/.zshenv; ls ~/.hermes/skills/voipms-sms/scripts/
- No VOIPMS environment variables found (empty output from env grep)
- No VOIPMS references found in ~/.hermes/.env, ~/.hermes/config.yaml, ~/.zshrc, or ~/.zshenv
- Scripts directory exists at ~/.hermes/skills/voipms-sms/scripts/ containing get_sms.py and send_sms.py
- Command exit code: 0, duration: 794ms, no error

## Concepts
- VOIPMS SMS integration
- environment variable configuration
- Hermes skills directory structure

## Files
- `~/.hermes/skills/voipms-sms/scripts/get_sms.py`
- `~/.hermes/skills/voipms-sms/scripts/send_sms.py`
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.zshrc`
- `~/.zshenv`

_Importance: 4 · Confidence: 1_
