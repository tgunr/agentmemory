---
type: CommandRun
title: Voice Control custom commands storage search timed out
description: macOS terminal find command exited with code 124 after ~182s
resource: agentmemory://observation/obs_mwzessja_6df03a1cd9aa
tags: ["Voice Control custom commands", "macOS plist preferences", "CoreSimulator Biome streams", "comando de búsqueda de Voice Control", "commandrun"]
timestamp: 2026-11-27T20:03:38.998884+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A terminal find command was run to locate where macOS stores Voice Control custom commands. The command timed out after approximately 182 seconds but still returned output before termination. The most relevant discovery is the custom commands plist file and Accessibility.VoiceControl biome stream locations, which indicate where voice command data persists on the system.

## Facts
- Command searched ~/Library for VoiceControl/CustomCommand files and timed out (exit 124, duration_ms 181786)
- Found custom commands plist at /Users/davec/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist
- Found Accessibility.VoiceControl biome streams in /Users/davec/Library/Biome/streams/restricted/ and multiple CoreSimulator device directories
- Found VoiceControl.framework and VoiceControlUI.framework symbols in Xcode iOS DeviceSupport for iPad13,4 and iPhone17,5
- Found Siri platform asset usage aliases referencing VoiceControl.AI.Production in CoreSimulator MobileAssets

## Concepts
- Voice Control custom commands
- macOS plist preferences
- CoreSimulator Biome streams
- comando de búsqueda de Voice Control

## Files
- `/Users/davec/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist`
- `/Users/davec/Library/Biome/streams/restricted/Accessibility.VoiceControl`

_Importance: 5 · Confidence: 1_
