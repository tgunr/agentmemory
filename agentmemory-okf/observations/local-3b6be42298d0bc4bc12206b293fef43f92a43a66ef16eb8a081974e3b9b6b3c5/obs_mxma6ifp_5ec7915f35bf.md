---
type: CommandRun
title: Searched Hermes config files for notification platform keys
description: grep for google_chat, teams, discord across ~/.hermes configs
resource: agentmemory://observation/obs_mxma6ifp_5ec7915f35bf
tags: ["Hermes configuration", "notification platform settings (google_chat, teams, discord)", "YAML config grep", "commandrun"]
timestamp: 2026-12-13T20:13:03.061689+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched Hermes YAML configuration files across the main config and seven profiles for notification platform integration keys (google_chat, teams, discord). Matches were found in the main config and profiles cc, designer, ollama, and systems at various line numbers, while ai, default, and worker profiles had none. This maps where chat/notification integrations are configured in the Hermes setup.

## Facts
- Command: for f in ~/.hermes/config.yaml ~/.hermes/profiles/*/config.yaml; do grep -n -E "^\s{0,4}(google_chat|teams|discord):" "$f" | head; done
- Main config /Users/davec/.hermes/config.yaml: discord at lines 234, 286, 411, 456, 748; google_chat at 446, 772; teams at 448, 781
- Profile cc: discord at 373, 524, 1014; google_chat at 1016; teams at 1026
- Profile designer: discord at 446, 1115; google_chat at 915, 1117; teams at 917, 1126
- Profile ollama: discord at 333, 479, 890; google_chat at 892; teams at 902
- Profile systems: discord at 377, 527, 1061; google_chat at 1063; teams at 1073
- Profiles ai, default, worker returned no matches; exit code 0, no error

## Concepts
- Hermes configuration
- notification platform settings (google_chat, teams, discord)
- YAML config grep

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
