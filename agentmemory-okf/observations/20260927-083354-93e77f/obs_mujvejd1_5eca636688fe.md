---
type: Observation
title: Inspected Affinity SDK command and document internals
description: Viewed commands.js transparency fill command and document.js selection setter in /tmp/affinity-sdk
resource: agentmemory://observation/obs_mujvejd1_5eca636688fe
tags: ["Affinity SDK", "DocumentCommand", "SetHatchFillAttributesCommandBuilderApi", "transparency fill", "CompoundCommandBuilder", "selection handling", "observation"]
timestamp: 2026-09-27T13:44:43.905293+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The agent inspected the Affinity SDK source to understand how transparency/hatch fill commands are constructed and how document selection is set and queried. These internals matter for composing commands and manipulating selections correctly.

## Facts
- commands.js lines 2130-2150 contain DocumentCommand.createTransparencyFillCommand(selection, contentType = ContentType.Main, useTextSelection = false, applyToAllFills = false), which returns a DocumentCommand wrapping SetHatchFillAttributesCommandBuilderApi.createTransparencyFillCommand(this.handle, contentType, useTextSelection, selection?.handle, applyToAllFills).
- The same region defines createCompoundCommand(subCmds): if subCmds is a Command it returns it directly, otherwise it builds a CompoundCommandBuilder and adds each command.
- commands.js exports AddChildNodesCommandBuilder, Command, and CompoundCommandBuilder.
- document.js lines 280-300 show a selection setter that accepts a Selection-like object: if items.isSelection it executes DocumentCommandApi.createSetSelectionCommand(items.handle); otherwise it assigns this.selection = SelectionsModule.Selection.create(this, items); a falsy value creates an empty selection via createSetSelectionCommand(SelectionsModule.Selection.createEmpty(this).handle).
- document.js exposes get hasKeyObject() { return this.selection.hasKeyObject; }.

## Concepts
- Affinity SDK
- DocumentCommand
- SetHatchFillAttributesCommandBuilderApi
- transparency fill
- CompoundCommandBuilder
- selection handling

## Files
- `/tmp/affinity-sdk/commands.js`
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
