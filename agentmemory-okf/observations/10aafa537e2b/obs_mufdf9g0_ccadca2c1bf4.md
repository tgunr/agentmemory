---
type: CommandRun
title: Find message handler methods in Hermes gateway code
description: Grep for _handle_message and _process_message definitions in gateway/ Python files
resource: agentmemory://observation/obs_mufdf9g0_ccadca2c1bf4
tags: ["Python async message handlers", "gateway architecture", "inbound message processing", "commandrun"]
timestamp: 2026-09-24T10:10:19.915619+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A grep across gateway/ Python files located multiple message-processing entry points, including platform-specific handlers in weixin and yuanbao and base-class helpers, plus inbound and turn-run dispatchers. These candidates map the inbound message flow and can guide further tracing of routing and execution.

## Facts
- gateway/platforms/yuanbao.py:2732 defines async def _process_message_background(self, event, session_key: str) -> None
- gateway/platforms/weixin.py:859 defines async def _process_message_safe(message: Dict[str, Any]) -> None, and line 865 defines async def _process_message(message: Dict[str, Any]) -> None
- gateway/platforms/base.py:3961 defines async def _handle_message_while_active(event: MessageEvent, session_key: str) -> None, and line 4398 defines async def _process_message_background(event: MessageEvent, session_key: str) -> None
- gateway/run_inbound.py:1275 defines async def _handle_message(event: MessageEvent) -> Optional[str]
- gateway/run_turn.py:2145 defines async def _handle_message_with_agent(event, source, _quick_key: str, run_generation: int)

## Concepts
- Python async message handlers
- gateway architecture
- inbound message processing

## Files
- `gateway/platforms/yuanbao.py`
- `gateway/platforms/weixin.py`
- `gateway/platforms/base.py`
- `gateway/run_inbound.py`
- `gateway/run_turn.py`

_Importance: 2 · Confidence: 1_
