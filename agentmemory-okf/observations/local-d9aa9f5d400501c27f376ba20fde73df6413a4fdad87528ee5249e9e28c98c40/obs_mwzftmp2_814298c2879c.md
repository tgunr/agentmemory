---
type: CommandRun
title: Reset TCC permissions and reconfigure BTT voice trigger
description: macOS setup for Categorize Panel Voice app
resource: agentmemory://observation/obs_mwzftmp2_814298c2879c
tags: ["macOS TCC", "tccutil", "BetterTouchTool trigger configuration", "keyboard shortcut automation", "shell script", "commandrun"]
timestamp: 2026-11-27T20:32:17.702578+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 6
confidence: 1
---
# Summary

A macOS terminal command reset microphone and speech recognition permissions for the Categorize Panel Voice app, replaced its BetterTouchTool trigger with a fresh keyboard shortcut, and cleared a scratch log. This was done to obtain fresh permission prompts and restore the voice app launch trigger. The command completed successfully and returned a new trigger UUID.

## Facts
- Ran tccutil reset Microphone com.davec.categorize-panel-voice and tccutil reset SpeechRecognition com.davec.categorize-panel-voice; both reset commands succeeded.
- Deleted the existing BetterTouchTool trigger with UUID 5A206B71-7AC4-48FB-8B72-2F5BF5E34879 using osascript.
- Added a new BetterTouchTool keyboard shortcut trigger named Categorize Panel Voice with key code 122 and modifier keys 8388608; its shell action runs open -W $HOME/Applications/Categorize Panel Voice.app.
- Removed the log file ~/.hermes/cache/scratch/categorize-voice.log and printed Ready; the command exited with code 0.
- Tool output included the new trigger UUID 4A79BB84-BE60-4D4A-A62E-4E76D53D63D8 after deletion and reset messages.

## Concepts
- macOS TCC
- tccutil
- BetterTouchTool trigger configuration
- keyboard shortcut automation
- shell script

## Files
- `~/.hermes/cache/scratch/categorize-voice.log`
- `$HOME/Applications/Categorize Panel Voice.app`

_Importance: 6 · Confidence: 1_
