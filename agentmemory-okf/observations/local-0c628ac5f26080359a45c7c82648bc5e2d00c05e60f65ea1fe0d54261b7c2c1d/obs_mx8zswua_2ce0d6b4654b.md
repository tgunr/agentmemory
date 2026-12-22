---
type: CommandRun
title: Gateway restart status and gateway log check
description: Terminal inspection of Hermes gateway restart timestamps and recent logs
resource: agentmemory://observation/obs_mx8zswua_2ce0d6b4654b
tags: ["Hermes gateway", "SIGUSR1 graceful restart", "supervisor relaunch", "exec approval prompts", "web-search-plus plugin", "log tailing", "commandrun"]
timestamp: 2026-12-04T13:01:32.098701+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 2
confidence: 1
---
# Summary

Checked Hermes gateway restart health by reading recent start timestamps and gateway logs. Logs confirm a graceful SIGUSR1 restart that drains active turns and relaunches under the supervisor, with exec approval prompts sent successfully and a long-running chat session completing normally. A new inbound message arrived immediately afterward, indicating the gateway was serving requests without issues.

## Facts
- Command ran echo of restart status plus tail -3 of ~/.hermes/gateway-starts.log and tail -12 of ~/.hermes/logs/gateway.log; exit_code 0 with no error.
- gateway-starts.log contains three restart timestamps: 1795985656.313106, 1796049436.898983, and 1796321665.026662.
- Log shows SIGUSR1 received at 2026-12-04 06:55:26 triggers a graceful gateway restart: drain active turns, exit, supervisor relaunches; explicitly not an in-process config reload, with a warn after 1800s while still serving normally.
- Three active chat sessions were on pid 25990: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6, local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53, and the current session local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d.
- Three exec approval text prompt sends succeeded for the current session, with message_ids 609d679f484446b5a581a60c9743f7cf, dfe085dcc7d34365855aedcd805ff8a1, and 0b152195d2f54e16b867063f9953b691.
- A prior response for session local-0c628ac5 completed after 1015.9s with 36 api_calls and 1819 chars, delivered to chat.
- At 2026-12-04 07:00:30 an inbound message arrived from user h:914c6a757f in chat h:19fc32476b with msg_len=28; web-search-plus native WebSearchProvider registration appears repeatedly in logs.

## Concepts
- Hermes gateway
- SIGUSR1 graceful restart
- supervisor relaunch
- exec approval prompts
- web-search-plus plugin
- log tailing

## Files
- `~/.hermes/gateway-starts.log`
- `~/.hermes/logs/gateway.log`

_Importance: 2 · Confidence: 1_
