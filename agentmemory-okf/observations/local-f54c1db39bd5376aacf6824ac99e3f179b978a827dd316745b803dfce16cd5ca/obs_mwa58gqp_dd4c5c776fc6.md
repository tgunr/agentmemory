---
type: CommandRun
title: Ollama blob listing terminated by SIGTERM
description: Diagnostic count of blobs on a fresh mount in /Volumes/ai/ollama/.ollama/models
resource: agentmemory://observation/obs_mwa58gqp_dd4c5c776fc6
tags: ["Ollama model blobs", "filesystem listing performance", "SIGTERM termination", "shell pipeline", "fresh mount", "commandrun"]
timestamp: 2026-11-10T03:41:39.644970+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 2
confidence: 1
---
# Summary

A diagnostic command tried to inventory Ollama blob files on a freshly mounted volume but was terminated before producing any listing results. This leaves the blob count and filesystem listing performance unconfirmed.

## Facts
- Command ran in /Volumes/ai/ollama/.ollama/models and attempted to list and count files in the blobs directory using ls -l blobs piped to wc -l.
- The listing was wrapped in timeout 240 inside a tool timeout of 280 seconds.
- Output contained only the header === full stat of 422 blobs (fresh mount) ===; no count or exit=$? line appeared.
- The command exited with code -15, meaning SIGTERM termination.
- The 422-blob count was stated in the command label but was not verified by the command output.

## Concepts
- Ollama model blobs
- filesystem listing performance
- SIGTERM termination
- shell pipeline
- fresh mount

## Files
- `/Volumes/ai/ollama/.ollama/models/blobs`

_Importance: 2 · Confidence: 1_
