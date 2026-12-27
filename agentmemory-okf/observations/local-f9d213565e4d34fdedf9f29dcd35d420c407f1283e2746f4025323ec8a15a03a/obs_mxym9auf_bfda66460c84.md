---
type: CommandRun
title: Explored Hermes agent codebase for credential patterns
description: Ran shell commands via execute_code to inspect desktop app and CLI subcommands
resource: agentmemory://observation/obs_mxym9auf_bfda66460c84
tags: ["credential management", "Hermes agent desktop app", "CLI subcommands", "codebase exploration", "commandrun"]
timestamp: 2026-12-22T11:24:22.695565+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An execute_code call ran four shell commands to explore the local Hermes agent installation. It listed the apps and desktop directories, searched for 'credential' in desktop TypeScript sources, checked social-media references for 'youtube', and inspected CLI subcommand files for credential handling. The results show credential-related code is spread across the desktop SDK, onboarding, remote setup, and assistant UI components, while the Python CLI exposes credential management through the auth subcommand.

## Facts
- The apps directory contains bootstrap-installer, desktop, docs, and shared
- 21 files under apps/desktop/src contain the string 'credential', including sdk/index.ts, sdk/profile-request.ts, and multiple onboarding and remote-setup components
- The references directory under social-media skills contains xurl.md and yuanbao.md; no youtube matches were found
- hermes_cli/subcommands/auth.py defines an 'auth' subcommand with an 'add' parser for managing pooled provider credentials
- The command execution took 6676 ms and completed successfully with no error

## Concepts
- credential management
- Hermes agent desktop app
- CLI subcommands
- codebase exploration

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/sdk/profile-request.ts`
- `/home/davec/.hermes/hermes-agent/hermes_cli/subcommands/auth.py`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/components/onboarding/index.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/components/remote-setup/use-remote-setup.ts`

_Importance: 5 · Confidence: 1_
