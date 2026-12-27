---
type: CommandRun
title: Desktop app React dependency audit
description: Checked package.json React deps and pnpm-lock resolutions in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mu9n09fo_75cf42edbaa8
tags: ["React 19", "React Compiler", "pnpm-lock.yaml", "package.json dependencies", "commandrun"]
timestamp: 2026-09-20T09:51:59.169584+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command audited React-related dependencies in the desktop app's package.json and attempted to resolve them from pnpm-lock.yaml. React 19.2.7 and React DOM 19.2.7 are confirmed as direct dependencies alongside React Router 8.3.0 and the React Compiler Babel plugin. The lockfile resolution check produced no output for the searched patterns.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- react 19.2.7 and react-dom 19.2.7 are declared dependencies
- react-router 8.3.0 is declared
- babel-plugin-react-compiler 1.0.0 is present, indicating React Compiler usage
- Other notable React deps: @assistant-ui/react 0.14.24, @tanstack/react-query 5.101.2, @tanstack/react-virtual 3.14.6, react-arborist 3.13.2, react-dnd-html5-backend 14.1.0, react-shiki 0.9.3
- Lockfile grep for react@ / react-dom@ patterns returned no matches
- Command exit code: 0

## Concepts
- React 19
- React Compiler
- pnpm-lock.yaml
- package.json dependencies

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/apps/desktop/pnpm-lock.yaml`
- `/tmp/kilo_reactver.txt`

_Importance: 5 · Confidence: 1_
