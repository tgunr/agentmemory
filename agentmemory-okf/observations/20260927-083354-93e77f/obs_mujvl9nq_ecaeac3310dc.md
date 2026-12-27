---
type: CommandRun
title: Explored brush fill command statics and CompoundCommandBuilder API
description: Ran grep/sed on commands.js and descriptioninterface.js in /tmp/affinity-sdk
resource: agentmemory://observation/obs_mujvl9nq_ecaeac3310dc
tags: ["brush fill command factory methods", "CompoundCommandBuilder.addCommand", "userDescription property", "commandrun"]
timestamp: 2026-09-27T13:49:57.920167+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

Inspected /tmp/affinity-sdk commands.js and descriptioninterface.js to map brush fill command factory methods and the userDescription property, confirming the CompoundCommandBuilder.addCommand signature used for composing document commands.

## Facts
- commands.js line 135: static createSetBrushFill(selection, fillDescriptorOrColour, options) wraps DocumentCommandApi.createSetBrushFillCommand
- commands.js lines 533, 586, 1126: createSetBrushFillIsAnchoredToSpread, createSetBrushHatchFillAttributes, createSetBrushFillOpacity statics exist
- descriptioninterface.js lines 50 and 109: get userDescription() and set userDescription(description)
- CompoundCommandBuilder.addCommand(command, useAsDescription) delegates to CompoundCommandBuilderApi.addCommand and returns this
- CompoundCommandBuilder extends HandleObject; createCommand() returns new DocumentCommand from CompoundCommandBuilderApi.createCommand

## Concepts
- brush fill command factory methods
- CompoundCommandBuilder.addCommand
- userDescription property

## Files
- `/tmp/affinity-sdk/commands.js`
- `/tmp/affinity-sdk/descriptioninterface.js`

_Importance: 5 · Confidence: 1_
