---
type: CommandRun
title: Explored Hermes scratch cache and triage state files
description: Terminal command listed ~/.hermes/cache/scratch/ and found triage-related files under ~/.hermes/
resource: agentmemory://observation/obs_mxybrajs_2d6dd7db8c8d
tags: ["Hermes agent", "triage state", "email inbox triage", "scratch cache", "commandrun"]
timestamp: 2026-12-22T06:30:26.344565+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 5
confidence: 1
---
# Summary

A terminal command explored the Hermes agent's scratch cache and located triage-related state files under ~/.hermes/. The scratch directory holds a large envidx.sqlite database (~100 MB) and an empty .last_prune marker. Multiple triage state files, logs, plugin catalog entries, and skill directories were discovered, indicating an active email/mail triage workflow.

## Facts
- Command: ls -la ~/.hermes/cache/scratch/; find ~/.hermes -maxdepth 3 -name '*inbox*state*' -o -maxdepth 3 -name '*triage*' 2>/dev/null | head
- Exit code 0, no error, duration 1256 ms
- Scratch cache contains envidx.sqlite (100,958,208 bytes) and empty .last_prune marker
- Found triage files: email-triage-state.json, mail-triage-state.json, email-triage-lastrun.txt(.bak), triage logs, plugin-catalog/triage.yaml
- Found skill directories: skills/email/email-inbox-triage, skills/devops/reverse-proxy-triage
- Task ID: cron:4146a8cc1cca:1ea317e05cab4a87ace5f0562377fc68

## Concepts
- Hermes agent
- triage state
- email inbox triage
- scratch cache

## Files
- `/Users/davec/.hermes/cache/scratch/envidx.sqlite`
- `/Users/davec/.hermes/cache/scratch/.last_prune`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/email-triage-lastrun.txt`
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/triage.yaml`
- `/Users/davec/.hermes/skills/email/email-inbox-triage`

_Importance: 5 · Confidence: 1_
