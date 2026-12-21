---
type: CommandRun
title: Affinity SDK compound command and executeCommand API inspection
description: Inspected commands.js and document.js in /tmp/affinity-sdk to map compound command construction and execution paths.
resource: agentmemory://observation/obs_mujveeym_e5a840224a28
tags: ["Affinity SDK", "CompoundCommandBuilder", "createCompoundCommand", "DocumentCommand", "executeCommand", "HandleObject", "native API bindings", "async Promise execution", "commandrun"]
timestamp: 2026-09-27T13:44:38.202558+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The inspection clarified how Affinity SDK commands are composed and executed: CompoundCommandBuilder accumulates subcommands through a native handle and then produces a DocumentCommand, while executeCommand delegates to the native API either synchronously or through an async Promise wrapper. This is useful for understanding how multi-step command workflows should be built and invoked.

## Facts
- commands.js line 1760 defines class CompoundCommandBuilder extends HandleObject.
- CompoundCommandBuilder.addCommand calls CompoundCommandBuilderApi.addCommand(this.handle, command.handle, useAsDescription) at line 1770.
- CompoundCommandBuilder.createCommand returns new DocumentCommand(CompoundCommandBuilderApi.createCommand(this.handle)) at line 1775, and create() returns new CompoundCommandBuilder(CompoundCommandBuilderApi.create()) at line 1779.
- commands.js line 2135 defines function createCompoundCommand(subCmds), which starts by calling CompoundCommandBuilder.create() at line 2140.
- document.js lines 285 and 293 call DocumentApi.executeCommand(this.handle, cmd).
- document.js line 315 defines executeCommand(documentCommand, preview), which calls DocumentApi.executeCommand(this.handle, documentCommand.handle, preview).
- An executeCommand(command, preview) wrapper returns a Promise that resolves after this.document.executeCommandAsync(command, callback, preview) and rejects when the callback receives an error.

## Concepts
- Affinity SDK
- CompoundCommandBuilder
- createCompoundCommand
- DocumentCommand
- executeCommand
- HandleObject
- native API bindings
- async Promise execution

## Files
- `/tmp/affinity-sdk/commands.js`
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
