---
type: CommandRun
title: Audio Hardware Diagnostic via Swift
description: Running a Swift script to inspect microphone authorization and input devices
resource: agentmemory://observation/obs_mxorr8va_54ef369492f1
tags: ["CoreAudio", "AVFoundation", "Swift diagnostic script", "audio device enumeration", "commandrun"]
timestamp: 2026-12-15T14:00:36.262732+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 4
confidence: 1
---
# Summary

A Swift script was compiled and executed using AVFoundation and CoreAudio to diagnose audio input availability. The results confirm that microphone permissions are granted and list the currently connected hardware devices.

## Facts
- Microphone authorization status is 3 (authorized).
- Detected input devices: USB Camera Audio (SunplusIT Inc), UC02 (Default), and Camo Microphone (Reincubate).
- All detected devices report mute status as 0 (not muted).

## Concepts
- CoreAudio
- AVFoundation
- Swift diagnostic script
- audio device enumeration

## Files
- `/tmp/audiodiag.swift`
- `/tmp/audiodiag`

_Importance: 4 · Confidence: 1_
