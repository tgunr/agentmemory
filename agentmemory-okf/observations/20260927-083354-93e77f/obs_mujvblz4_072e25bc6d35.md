---
type: CommandRun
title: Inspect DescriptionInterface implementation
description: Examining descriptioninterface.js in affinity-sdk
resource: agentmemory://observation/obs_mujvblz4_072e25bc6d35
tags: ["HandleObject pattern", "Proxy/Wrapper pattern", "affinity:dom", "JavaScript getters", "commandrun"]
timestamp: 2026-09-27T13:42:27.324685+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

The user inspected the source code of DescriptionInterface to understand how it interfaces with the DOM API. The class acts as a wrapper around DescriptionInterfaceApi, delegating most property access to the API via a handle.

## Facts
- DescriptionInterface extends HandleObject
- It uses DescriptionInterfaceApi from 'affinity:dom' for core logic
- Provides getters for userDescription, description, defaultDescription, and defaultDescriptionForDisplay
- Implements getTagColour which returns a Colour object based on a colourHandle

## Concepts
- HandleObject pattern
- Proxy/Wrapper pattern
- affinity:dom
- JavaScript getters

## Files
- `/tmp/affinity-sdk/descriptioninterface.js`

_Importance: 4 · Confidence: 1_
