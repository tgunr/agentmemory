---
type: CommandRun
title: Probe Hermes config for API server port, listener on 9120, and skill paths
description: Diagnostic terminal command investigating Hermes agent API server and available skills
resource: agentmemory://observation/obs_mxuwmfuv_44e5e7811972
tags: ["Hermes agent configuration", "port listening diagnostics", "API server port discovery", "skill inventory", "ss -ltnp", "commandrun"]
timestamp: 2026-12-19T21:03:27.175994+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 4
confidence: 1
---
# Summary

The agent ran a diagnostic grep/find across Hermes configs and documentation to locate the API server setting (likely port 8642), found no config references, but discovered a Hermes process listening locally on port 9120. It also enumerated existing skill directories under ~/.hermes/skills to see what capabilities are registered. This clarifies the live Hermes service binding and skill inventory, though the expected 8642 API server config was absent.

## Facts
- No matches for "api_server" or "8642" in /home/davec/.hermes/config.yaml or /home/davec/.hermes/profiles/*/config.yaml
- Port 9120 is listening on 127.0.0.1:9120, owned by process "hermes" (pid 2874844, fd=5, backlog 2048)
- No docs files matching *api*server* or *gateway* under /home/davec/.hermes/hermes-agent/docs
- No SKILL.md under /home/davec/.hermes/skills with "hermes" in path; found skills including legal/diy-legal-docs, legal/legal-evidence-documents, mlops/turboquant-model-switch, mlops/tq-serve-debug, mlops/free-model-benchmark, mlops/turboquant-mlx-run, mlops/mlops-tools, diy/SKILL.md, macos/samba-mount-access, macos/macos-menubar-apps
- Command exited with code 0

## Concepts
- Hermes agent configuration
- port listening diagnostics
- API server port discovery
- skill inventory
- ss -ltnp

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/profiles/*/config.yaml`
- `/home/davec/.hermes/hermes-agent/docs`
- `/home/davec/.hermes/skills/legal/diy-legal-docs/SKILL.md`
- `/home/davec/.hermes/skills/legal/legal-evidence-documents/SKILL.md`
- `/home/davec/.hermes/skills/mlops/turboquant-model-switch/SKILL.md`
- `/home/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`
- `/home/davec/.hermes/skills/mlops/free-model-benchmark/SKILL.md`
- `/home/davec/.hermes/skills/mlops/turboquant-mlx-run/SKILL.md`
- `/home/davec/.hermes/skills/mlops/mlops-tools/SKILL.md`
- `/home/davec/.hermes/skills/diy/SKILL.md`
- `/home/davec/.hermes/skills/macos/samba-mount-access/SKILL.md`
- `/home/davec/.hermes/skills/macos/macos-menubar-apps/SKILL.md`

_Importance: 4 · Confidence: 1_
