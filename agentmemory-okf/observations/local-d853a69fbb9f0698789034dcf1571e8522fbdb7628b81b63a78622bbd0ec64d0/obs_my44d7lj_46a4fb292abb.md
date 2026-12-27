---
type: CommandRun
title: Queried library_export.xml for selected tracks
description: Inspected iTunes/Music library plist for Stoned Soul Picnic and A-HA tracks
resource: agentmemory://observation/obs_my44d7lj_46a4fb292abb
tags: ["iTunes library plist", "Apple Music Match", "track deduplication", "commandrun"]
timestamp: 2026-12-26T07:50:09.079838+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

The command parsed the Music library plist and printed four relevant entries: two remote "Stoned Soul Picnic" records (one matched, one unmatched) and two local a-Ha files (Take On Me matched, Train Of Thought unmatched). This reveals duplicate/unmatched library state differences worth reconciling.

## Facts
- Stoned Soul Picnic (ID 092D2774D79E384C): Track Type=Remote, Matched=True, Location=None
- Stoned Soul Picnic (ID 923150AA04F86DEE): Track Type=Remote, Matched=None, Location=None
- Take On Me (ID CBEE0F1CCB5FB922): Track Type=File, Matched=True, Location=file:///Volumes/alpha/media/itunes/Music/Media.localized/Music/a-Ha/Hunting%20High%20And%20Low/01%20Take%20On%20Me.m4a
- Train Of Thought (ID 2563C9E01077FADB): Track Type=File, Matched=None, Location=file:///Volumes/alpha/media/itunes/Music/Media.localized/Music/a-Ha/Hunting%20High%20And%20Low/02%20Train%20Of%20Thought.m4a
- Source file: /tmp/hermes-music/library_export.xml

## Concepts
- iTunes library plist
- Apple Music Match
- track deduplication

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
