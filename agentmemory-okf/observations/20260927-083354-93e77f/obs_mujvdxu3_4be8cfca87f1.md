---
type: CommandRun
title: Read nodes.js lines 630-660 showing node property getters and setters
description: Terminal sed extraction from /tmp/affinity-sdk/nodes.js
resource: agentmemory://observation/obs_mujvdxu3_4be8cfca87f1
tags: ["Command pattern", "Getter/setter delegation", "Lazy initialization", "Editability interface", "DocumentCommand", "commandrun"]
timestamp: 2026-09-27T13:44:16.007376+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Inspected lines 630-660 of nodes.js in the affinity-sdk project. The code exposes description and tagColour getters/setters that route through a descriptionInterface or issue DocumentCommand instances via document.executeCommand, and lazily builds an editability interface from a native handle via NodeApi.

## Facts
- File path: /tmp/affinity-sdk/nodes.js
- get defaultDescription() delegates to descriptionInterface.defaultDescription
- get defaultDescriptionForDisplay() delegates to descriptionInterface.defaultDescriptionForDisplay
- get tagColour() delegates to descriptionInterface.tagColour
- set userDescription(desc) creates DocumentCommand.createSetDescription and executes via document.executeCommand(cmd)
- set tagColour(colour) creates DocumentCommand.createSetTagColour and executes via document.executeCommand(cmd)
- Private field #editabilityInterface lazily initialized via EditabilityInterfaceModule.EditabilityInterface wrapping NodeApi.getEditabilityInterface(this.handle)
- get isEditable() begins at line 660 (cut off)
- Exit code 0, no error

## Concepts
- Command pattern
- Getter/setter delegation
- Lazy initialization
- Editability interface
- DocumentCommand

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
