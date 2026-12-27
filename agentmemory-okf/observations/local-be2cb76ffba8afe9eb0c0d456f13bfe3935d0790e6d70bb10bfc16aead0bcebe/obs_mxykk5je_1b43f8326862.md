---
type: CommandRun
title: Gateway log search reveals recurring YAML config parse failures
description: Grep of /home/davec/.hermes/logs/gateway.log for 04:06–04:08 entries to diagnose config errors
resource: agentmemory://observation/obs_mxykk5je_1b43f8326862
tags: ["YAML syntax error", "config.yaml parsing", "Hermes gateway", "gateway log diagnostics", "secret redaction", "agent budget / max iterations", "commandrun"]
timestamp: 2026-12-22T10:36:49.802190+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A log search for gateway activity between 04:06 and 04:08 showed repeated config.yaml YAML parse failures causing the gateway to fall back to .env/gateway.json values. The error anchors near lines 885–889 of the config file suggest a malformed YAML entry (unexpected '?' after "- google" and the "webapp:" key), which needs inspection to restore normal config loading. Startup logs also captured gateway runtime paths, limits, and security features.

## Facts
- Repeated warnings on 2026-12-17 04:06:03–04:08:50: config.yaml failed to parse, falling back to .env / gateway.json values (check /home/davec/.hermes/config.yaml for syntax errors)
- YAML parse error points to line 885 column 3: "- google" expected block end but found '?', and line 889 column 3: "webapp:" — indicating a syntax/indentation problem in config.yaml
- An inbound message was logged on 2026-12-05 04:07:58 from user h:6b9219e85c in chat h:7b1d51462a with msg_len=600 and no reply_to_id
- Gateway startup on 2026-12-18 04:06:02–09: control socket at /home/davec/.hermes/gateway.sock, session storage /home/davec/.hermes/sessions, agent budget max_iterations=150 (from agent.max_turns or HERMES_MAX_ITERATIONS bridge), secret redaction ENABLED, previous gateway exited cleanly, connecting to email

## Concepts
- YAML syntax error
- config.yaml parsing
- Hermes gateway
- gateway log diagnostics
- secret redaction
- agent budget / max iterations

## Files
- `/home/davec/.hermes/logs/gateway.log`
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
