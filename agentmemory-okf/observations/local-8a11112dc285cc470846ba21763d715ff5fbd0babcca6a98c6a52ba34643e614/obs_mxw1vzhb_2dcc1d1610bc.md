---
type: discovery
title: Located Freefall build artifacts and app bundle
description: Terminal command searched for build directories, /Applications bundle, and running Freefall processes
resource: agentmemory://observation/obs_mxw1vzhb_2dcc1d1610bc
tags: ["build artifacts", "macOS app bundle", "process discovery", "Freefall", "discovery"]
timestamp: 2026-12-20T16:18:36.767817+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 2
confidence: 1
---
# Summary

A terminal discovery command was executed to locate Freefall build artifacts and check for a running application. It found both .build and build directories under the app workspace, confirmed Freefall.app exists in /Applications, and identified two active processes (PIDs 93039 and 93685) related to the Hermes agent/runtime. The operation completed successfully in 785ms, verifying the presence of build output and an installed macOS app bundle.

## Facts
- Build directory found at /Users/davec/Work/freefall/app/build
- Build directory found at /Users/davec/Work/freefall/app/.build
- Freefall.app bundle found in /Applications
- Running process PID 93039 associated with zsh/hermes agent
- Running process PID 93685 associated with bash Hermes runtime passthrough
- Command completed successfully in 785ms with no error
- Task ID: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614

## Concepts
- build artifacts
- macOS app bundle
- process discovery
- Freefall

## Files
- `/Users/davec/Work/freefall/app/build`
- `/Users/davec/Work/freefall/app/.build`
- `/Applications/Freefall.app`

_Importance: 2 · Confidence: 1_
