---
type: CommandRun
title: Checked launchd ollama jobs status
description: Verified whether com.ollama.ollama and net.polymicro.ollama are loaded and running
resource: agentmemory://observation/obs_mta8ksf1_a8bcc61e8ee1
tags: ["launchd", "macOS launchd services", "ollama service", "commandrun"]
timestamp: 2026-08-26T15:16:06.489806+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect launchd jobs related to ollama. Found that com.ollama.ollama is loaded but not running (exited state), while net.polymicro.ollama is not loaded at all. This indicates the ollama service is not currently active and may need to be started or loaded.

## Facts
- com.ollama.ollama is loaded by launchd but its job state is exited/not running
- PID 97267's parent is launchd (PID 1)
- net.polymicro.ollama is NOT currently loaded in launchd
- Other net.polymicro jobs are loaded: net.polymicro.network.customroutes, net.polymicro.audiomonitor, net.polymicro.network.routes10gb
- com.ollama.ollama path submitted by smd.108, job state = exited

## Concepts
- launchd
- macOS launchd services
- ollama service

## Files
- `/sbin/launchd`

_Importance: 5 · Confidence: 1_
