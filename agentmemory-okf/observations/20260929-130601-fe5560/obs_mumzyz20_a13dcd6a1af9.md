---
type: CommandRun
title: Grep for exec/dispatch in desktop slash commands source
description: Searched desktop-slash-commands.ts for exec and dispatch references to understand command routing
resource: agentmemory://observation/obs_mumzyz20_a13dcd6a1af9
tags: ["slash command dispatcher", "exec surface", "command.dispatch", "slash.exec", "desktop slash commands", "commandrun"]
timestamp: 2026-09-29T18:15:54.357113+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran a grep over the desktop slash commands TypeScript source to map how exec and dispatch surfaces are used. The results show a dispatcher model where commands default to kind 'exec' unless they are RPC actions, with the dispatcher routing via requestGateway and buildParams. This clarifies the command execution architecture for future edits.

## Facts
- File inspected: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts
- Grep pattern was exec\\|dispatch; produced a SyntaxWarning about invalid escape sequence "|"
- Line 153 defines const exec = (): DesktopCommandSurface => ({ kind: 'exec' })
- Line 164: dispatcher calls requestGateway(surface.rpc, surface.buildParams(ctx))
- Line 175: registry commands without a surface row default to exec
- Lines 250-271 note /compress and /btw are actions (RPC), not exec
- Line 559/579: execution gated by isDesktopSlashCommand
- Exit code 0, output 2039 bytes, no truncation

## Concepts
- slash command dispatcher
- exec surface
- command.dispatch
- slash.exec
- desktop slash commands

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 4 · Confidence: 1_
