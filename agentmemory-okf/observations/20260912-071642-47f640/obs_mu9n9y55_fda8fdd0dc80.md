---
type: CommandRun
title: JSX/jsxs usage sweep in kilo-usage plugin.js
description: Terminal command searched for React JSX calls and verified syntax
resource: agentmemory://observation/obs_mu9n9y55_fda8fdd0dc80
tags: ["React JSX runtime", "jsx/jsxs", "React props requirement", "commandrun"]
timestamp: 2026-09-20T09:59:31.092835+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command swept plugin.js for all jsx/jsxs/createElement calls, checked for bare calls without props, and ran a Node syntax check. It confirmed JSX usage at lines 75, 77, and 102, documented the requirement to always pass props to jsx(), and verified the file parses cleanly.

## Facts
- File: ~/.hermes/desktop-plugins/kilo-usage/plugin.js
- Line 19: imports jsx and jsxs from 'react/jsx-runtime'
- Line 75: return jsx(Tip, { ... })
- Line 77: children: jsx('span', { ... })
- Line 102: render: () => jsx(KiloUsageChip, {})
- Comment at lines 99-100 warns props MUST be passed because React production jsx() reads config.key; jsx(KiloUsageChip) throws "Cannot read properties of undefined"
- node --check passed with OK; output saved to /tmp/kilo_sweep.txt
- Bare-call detector matched lines 75, 100 (comment), and 102

## Concepts
- React JSX runtime
- jsx/jsxs
- React props requirement

## Files
- `~/.hermes/desktop-plugins/kilo-usage/plugin.js`
- `/tmp/kilo_sweep.txt`

_Importance: 5 · Confidence: 1_
