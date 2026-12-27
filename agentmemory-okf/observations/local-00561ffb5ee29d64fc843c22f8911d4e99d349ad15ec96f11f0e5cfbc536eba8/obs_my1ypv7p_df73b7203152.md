---
type: CommandRun
title: Inspected Hermes secrets docs, local docs, web login, and listening ports
description: execute_code ran four diagnostic commands
resource: agentmemory://observation/obs_my1ypv7p_df73b7203152
tags: ["VoIP.ms credentials", "Hermes web login", "local service port", "commandrun"]
timestamp: 2026-12-24T19:36:29.509559+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

The diagnostics confirmed where voip.ms credentials are documented without exposing their values, listed available local documentation, verified the Hermes web UI presents a sign-in page, and identified the local Hermes service listening on port 9120. No errors occurred.

## Facts
- ~/.hermes/secrets/README.md documents voip.ms credentials stored in ~/.hermes/secrets/voipms.env with exported VOIPMS_* variables.
- The README states credentials must never be echoed and the REST API is https://voip.ms/api/v1/rest.php requiring User-Agent: Mozilla/5.0.
- ~/.hermes/docs contains local_models.md.
- https://hermes.polymicro.net/ returned HTTP 200 after redirecting to /login?next=/ with page title "Sign in — Hermes Agent".
- ss showed the hermes process (pid 2976847) listening on 127.0.0.1:9120.

## Concepts
- VoIP.ms credentials
- Hermes web login
- local service port

## Files
- `/home/davec/.hermes/secrets/README.md`
- `/home/davec/.hermes/docs/local_models.md`

_Importance: 4 · Confidence: 1_
