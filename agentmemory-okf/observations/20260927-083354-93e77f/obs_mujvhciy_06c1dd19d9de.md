---
type: CommandRun
title: Affinity SDK API inspection: colours, set tag colour, rootNode
description: Inspected Affinity SDK JS API surface in /tmp/affinity-sdk
resource: agentmemory://observation/obs_mujvhciy_06c1dd19d9de
tags: ["Affinity SDK", "JavaScript API", "colour constructors", "DocumentCommand", "lazy rootNode property", "CommonJS require modules", "commandrun"]
timestamp: 2026-09-27T13:46:55.016410+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

Inspection established the available colour constructors and the exact signature for setting a tag colour through a DocumentCommand. It also clarified lazy root node access and the affinity module require style used by SDK examples and tests.

## Facts
- In /tmp/affinity-sdk/colours.js, Colour exposes static constructors createRGBA8, createRGBA16, createRGBAuf, createIA8, createIA16, createCMYKA8, createCMYKAf, createLABA16, and createHSLAf near lines 53-85.
- /tmp/affinity-sdk/commands.js line 296 defines static createSetTagColour(selection, colour) returning new DocumentCommand(DocumentCommandApi.createSetTagColourCommand(selection?.handle, colour.handle)).
- /tmp/affinity-sdk/document.js lines 270-274 define private #rootNode and a lazy get rootNode that wraps DocumentApi.getRootNode(this.handle) in NodesModule.DocumentNode.
- Bootstrap uses require('affinity:application') in application.js line 34, require('affinity:ui') for UiApi, and require('affinity:dom') for ArtboardInterfaceApi and ArtboardPropertiesApi in artboardinterface.js and artboardproperties.js.

## Concepts
- Affinity SDK
- JavaScript API
- colour constructors
- DocumentCommand
- lazy rootNode property
- CommonJS require modules

## Files
- `/tmp/affinity-sdk/colours.js`
- `/tmp/affinity-sdk/commands.js`
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/application.js`
- `/tmp/affinity-sdk/artboardinterface.js`
- `/tmp/affinity-sdk/artboardproperties.js`

_Importance: 4 · Confidence: 1_
