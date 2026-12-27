---
type: CommandRun
title: React JSX runtime props behavior test
description: Node script testing rt.jsx with no props, empty props, and key prop
resource: agentmemory://observation/obs_mu9n03mj_06ddcc734d68
tags: ["React JSX runtime", "react/jsx-runtime", "JSX props handling", "commandrun"]
timestamp: 2026-09-20T09:51:51.638323+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A Node.js script tested React's JSX runtime (react/jsx-runtime) behavior across three prop scenarios. Calling jsx() with no props threw a TypeError about reading 'children' from undefined, while passing an empty props object or a props object containing only a key both succeeded without throwing. This confirms that jsx() requires a props argument (even if empty) to avoid accessing undefined children.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent with a 30s timeout
- rt.jsx(C) with no props threw TypeError: Cannot read properties of undefined (reading 'children')
- rt.jsx(C, {}) with empty props object did not throw
- rt.jsx(C, { key: 'x' }) with a key prop did not throw
- Output included a React warning about spreading key props into JSX
- Exit code was 0, no error reported

## Concepts
- React JSX runtime
- react/jsx-runtime
- JSX props handling

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
