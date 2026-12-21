---
type: Error
title: Failed to write BlueBubbles removal case study
description: skill_manage write_file action malformed, returned unknown action error
resource: agentmemory://observation/obs_mtbllzw4_aaf2eb5638a6
tags: ["BlueBubbles adapter", "Hermes gateway configuration", "environment variable precedence", "error"]
timestamp: 2026-08-27T14:08:44.016956+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A skill_manage call failed because the action parameter was malformed (concatenated with argument metadata), returning an unknown action error. The intended content was a case study explaining that BlueBubbles kept reconnecting because .env credentials overrode the config.yaml enabled: false flag, with remediation steps and verification showing the issue is resolved.

## Facts
- Tool skill_manage attempted write_file targeting references/bluebubbles-case.md under skill hermes-gateway-platforms
- Output returned success: false with error "Unknown action" because action string was concatenated with argument keys/values
- Case study documents BlueBubbles adapter reconnecting forever despite platforms.bluebubbles.enabled: false in config.yaml
- Root cause: .env vars (BLUEBUBBLES_SERVER_URL, BLUEBUBBLES_PASSWORD, BLUEBUBBLES_WEBHOOK_HOST, BLUEBUBBLES_ALLOWED_USERS, BLUEBUBBLES_HOME_CHANNEL) overrode the config flag; adapter preferred env credentials
- Remediation: strip env vars from all .env files, unset config block via hermes_cli CLI, delete stale pending message, restart gateway via launchctl kickstart
- Verification: grep found no bluebobble references; gateway PID 4454 running with 1 platform (email); post-restart log has 0 bluebobble lines

## Concepts
- BlueBubbles adapter
- Hermes gateway configuration
- environment variable precedence

## Files
- `references/bluebubbles-case.md`

_Importance: 5 · Confidence: 1_
