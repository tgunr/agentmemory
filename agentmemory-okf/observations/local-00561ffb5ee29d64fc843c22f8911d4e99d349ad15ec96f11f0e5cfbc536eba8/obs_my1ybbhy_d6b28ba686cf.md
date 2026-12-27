---
type: CommandRun
title: Inspect Hermes webapp auth files and gateway logs
description: Ran read-only diagnostics via execute_code
resource: agentmemory://observation/obs_my1ybbhy_d6b28ba686cf
tags: ["Hermes dashboard auth", "basic auth", "gateway logs", "commandrun"]
timestamp: 2026-12-24T19:25:10.774859+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Diagnostic commands listed the Hermes webapp directory, searched gateway logs for webapp/basic-auth/sign-in references, and inspected part of config.yaml with secret redaction. The logs consistently show the dashboard basic auth provider registering username admin, while the webapp directory contains launch, token, and session files.

## Facts
- /home/davec/.hermes/webapp contains launch-e39c72c7ea9204f3.html, native-sign-in-tokens.json, and session-token.
- gateway.log repeatedly shows dashboard-auth-basic registered password provider with username=admin.
- config.yaml lines 208-222 were inspected with any secret value redacted.
- The command completed successfully with no error.

## Concepts
- Hermes dashboard auth
- basic auth
- gateway logs

## Files
- `/home/davec/.hermes/webapp/launch-e39c72c7ea9204f3.html`
- `/home/davec/.hermes/webapp/native-sign-in-tokens.json`
- `/home/davec/.hermes/webapp/session-token`
- `/home/davec/.hermes/logs/gateway.log`
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
