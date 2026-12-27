---
type: CommandRun
title: AST inspection of hermes_constants.py type annotations
description: Parsed module-level AnnAssign and Assign nodes in hermes_constants.py
resource: agentmemory://observation/obs_mugcnrg0_a0a322de0f49
tags: ["Python AST parsing", "module-level type annotations", "ContextVar", "hermes_constants.py", "commandrun"]
timestamp: 2026-09-25T02:36:43.051630+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

An execute_code call ran an AST parser over hermes_constants.py to enumerate module-level type annotations and assignments. The output confirms _HERMES_HOME_OVERRIDE is a ContextVar[str | object] initialized on line 18, along with several other typed constants including frozenset[str], tuple[str, ...], and Union[str, None] annotations.

## Facts
- File inspected: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- _profile_fallback_warned: bool = False
- _HERMES_HOME_OVERRIDE: ContextVar[str | object] = ContextVar('_HERMES_HOME_OVERRIDE', default=_UNSET)
- INDICATOR_STYLES: tuple[str, ...] = ('ascii', 'emoji', 'kaomoji', 'unicode')
- DEFAULT_INDICATOR_STYLE: str = 'kaomoji'
- _HOME_KEY_CACHE: dict[str, str]
- _PINNED_PROCESS_HERMES_HOME: Union[str, None]
- LOCAL_RUNTIME_ROOT_DIRS: frozenset[str]
- OPENROUTER_VARIANT_SUFFIXES: frozenset[str]
- _HERMES_HOME_MARKERS and _HERMES_NODE_TARGET_MAJOR are plain Assign targets

## Concepts
- Python AST parsing
- module-level type annotations
- ContextVar
- hermes_constants.py

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
