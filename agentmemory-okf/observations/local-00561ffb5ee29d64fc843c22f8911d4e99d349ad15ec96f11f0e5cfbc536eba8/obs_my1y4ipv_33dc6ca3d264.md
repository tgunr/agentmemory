---
type: CommandRun
title: List ~/.hermes directory and search for "polymicro"
description: Explored Hermes home directory and searched for polymicro references
resource: agentmemory://observation/obs_my1y4ipv_33dc6ca3d264
tags: ["Hermes configuration directory", "file search", "commandrun"]
timestamp: 2026-12-24T19:19:53.539552+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 2
confidence: 1
---
# Summary

Ran ls on ~/.hermes and searched the directory for "polymicro". The listing shows extensive config backups and runtime state files, but no polymicro references appeared in the visible search output.

## Facts
- ~/.hermes/ contains config.yaml (31,600 bytes, modified Dec 22 13:12) plus numerous dated backups
- auth.json present (16,621 bytes) along with many JSON result/cache files
- Search for "polymicro" in /home/davec/.hermes returned no visible matches before truncation
- Directory contains ~92 subdirectories and ~308MB total size

## Concepts
- Hermes configuration directory
- file search

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
