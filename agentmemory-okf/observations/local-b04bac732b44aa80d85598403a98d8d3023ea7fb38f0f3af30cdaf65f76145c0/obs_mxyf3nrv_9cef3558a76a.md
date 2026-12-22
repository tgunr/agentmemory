---
type: CommandRun
title: Grep verb-based dispatch in control_dispatch.py
description: Inspected /home/davec/.hermes/hermes-agent/gateway/control_dispatch.py for dispatch structure
resource: agentmemory://observation/obs_mxyf3nrv_9cef3558a76a
tags: ["verb-based dispatch", "control router", "Python async dispatch", "ディスパッチ制御", "commandrun"]
timestamp: 2026-12-22T08:04:02.203406+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A grep revealed that control_dispatch.py implements a verb-based router: it builds a _by_verb map in __init__, resolves an executor in async dispatch() by looking up the request's "verb" field with a fallback to _controls, and closes all executors in close(). This is the core control-message dispatch mechanism for the Hermes agent gateway.

## Facts
- Line 12 defines __init__(self) -> None
- Line 14 initializes self._by_verb dictionary mapping verbs to executors
- Line 24 defines async dispatch( method
- Line 33 extracts verb from request dict via request.get('verb')
- Line 34 selects executor via self._by_verb.get(verb, self._controls) with fallback to self._controls
- Line 37 defines close(self) -> None that iterates all executors including self._controls

## Concepts
- verb-based dispatch
- control router
- Python async dispatch
- ディスパッチ制御

## Files
- `/home/davec/.hermes/hermes-agent/gateway/control_dispatch.py`

_Importance: 5 · Confidence: 1_
