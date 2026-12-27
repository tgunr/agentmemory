---
type: CommandRun
title: Inspect Music media folders and duplicate Rockin Jukebox
description: Checked Apple Music media folder preferences and local/alpha media locations
resource: agentmemory://observation/obs_my42qb8w_56a7fde146ef
tags: ["Apple Music media folder", "macOS defaults", "duplicate artist folders", "commandrun"]
timestamp: 2026-12-26T07:04:21.104744+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

The command inspected Apple Music preferences and both the configured alpha media folder and the local home media folder. It confirmed the configured media folder is on /Volumes/alpha, while a separate Rockin' Jukebox artist folder with many singles exists in the local home media folder.

## Facts
- com.apple.Music media-folder-url is file:///Volumes/alpha/media/itunes/Music/Media.localized/
- /Volumes/alpha/media/itunes/Music/Media.localized/Apple Music contains 2 Unlimited, 38 Special, 5th Dimension, a-ha, Aloen, Compilations, Halestorm, Spooky Tooth, The Young Rascals, and ZZ Top
- /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox contains many single-track folders
- Home media folder also contains /Users/davec/Music/Music/Media.localized/Music with artists such as Amos, Tori and Everlast

## Concepts
- Apple Music media folder
- macOS defaults
- duplicate artist folders

_Importance: 4 · Confidence: 1_
