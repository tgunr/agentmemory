---
type: CommandRun
title: Inspect iTunes library XML metadata keys
description: Filtered plist track keys in /Volumes/alpha/media/itunes
resource: agentmemory://observation/obs_my42qeck_3f77a1c9262a
tags: ["iTunes library XML", "plistlib", "metadata inspection", "commandrun"]
timestamp: 2026-12-26T07:04:25.124663+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

A short Python inspection parsed the iTunes Music Library XML and listed relevant track metadata keys. The available keys among the filtered set were Kind, Location, Matched, and Purchased.

## Facts
- Command parsed iTunes Music Library.xml with Python plistlib.
- Filtered keys matching loud, Kind, Purchased, Location, or Match were Kind, Location, Matched, and Purchased.
- No loudness or cloud-status style key appeared in the filtered result.

## Concepts
- iTunes library XML
- plistlib
- metadata inspection

## Files
- `/Volumes/alpha/media/itunes/iTunes Music Library.xml`

_Importance: 3 · Confidence: 1_
