---
type: CommandRun
title: Read Hermes persona config files
description: cat ~/.hermes/SOUL.md, worker profile SOUL.md, and grep config.yaml for soul/persona references
resource: agentmemory://observation/obs_muwdzi5h_3511e8a008b4
tags: ["agent persona configuration", "Hermes agent", "Nous Research", "commandrun"]
timestamp: 2026-10-06T07:58:09.314037+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

A terminal command read the Hermes agent persona files and searched config.yaml for persona-related keys, confirming the concise direct-response persona configuration and the empty persona_prompt_file setting.

## Facts
- ~/.hermes/SOUL.md defines Hermes Agent persona built by Nous Research with direct-response rules
- Operational rule 1: scratch/temp/verification scripts must use /tmp via mktemp -t hermes-verify-... and never /var/folders
- Operational rule 2: /Volumes/davec is a Samba mount where SwiftPM fails; fixes are --build-path /tmp or moving project to ~/Desktop
- ~/.hermes/profiles/worker/SOUL.md contains identical persona text
- ~/.hermes/config.yaml line 16 has personalities, line 275 has personality: concise, line 1159 has persona_prompt_file: ""

## Concepts
- agent persona configuration
- Hermes agent
- Nous Research

## Files
- `~/.hermes/SOUL.md`
- `~/.hermes/profiles/worker/SOUL.md`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
