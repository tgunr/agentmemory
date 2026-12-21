---
type: CommandRun
title: Inspected Hermes config and browser vault tool references
description: Read config.yaml sections and grepped browser_vault_tool.py for vault storage hints
resource: agentmemory://observation/obs_mxf1uzqx_ee2c6811c364
tags: ["Hermes configuration", "YAML config inspection", "browser automation vault", "agent.vault_store", "model switching scripts", "TQ4 quantized models", "Bitwarden secrets", "commandrun"]
timestamp: 2026-12-08T18:45:45.465844+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 5
confidence: 1
---
# Summary

The user inspected Hermes configuration to understand browser settings, checkpoints, model-switching exec tasks, secret storage options, and session reset behavior. The vault search established that browser credential filling and unlocking rely on an agent.vault_store abstraction, but the concrete storage location or format was not identified by the grep.

## Facts
- Command ran from /Users/davec/.hermes and read config.yaml lines around 115-150 and 1120-1150, plus grepped hermes-agent/tools/browser_vault_tool.py for vault storage-related terms.
- Config shows refresh_interval 3600; browser allow_private_urls false, auto_local_for_private_urls true, use_real_profile true, Chrome executable /Applications/Google Chrome.app/Contents/MacOS/Google Chrome, command_timeout 30, inactivity_timeout 120, record_sessions false, and checkpoints enabled with max_snapshots 20 and min_interval_hours 24.
- Config includes exec tasks tq14 and tq27 that run bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14 or 27 to start a 14B or 27B TQ4 model on port 8000 and switch Hermes to it; an 8B TQ4 task is also described as starting 8B TQ4 on :8000 and switching Hermes to it.
- Secrets section has bitwarden enabled false, auto_install true, cache_ttl_seconds 300, and override_existing true with project_id and server_url empty; security has allow_lazy_installs true, allow_private_urls false, redact_secrets true, and website_blocklist disabled with empty domains.
- session_reset is set to at_hour 4 and idle_minutes 1440.
- browser_vault_tool.py imports or calls agent.vault_store functions including normalize_origin, get_vault_store, add_item, browser_vault_fill, browser_vault_unlock, scrub_secret_from_text, and constants ADDRESS_FIELDS and PAYMENT_FIELDS, with matches at lines 355, 494, 520, 543, 549, 688, 815, 1007, and 1102.
- The grep did not expose an explicit vault backend file path or database format such as SQLite or JSON; it only shows vault operations delegated to agent.vault_store.

## Concepts
- Hermes configuration
- YAML config inspection
- browser automation vault
- agent.vault_store
- model switching scripts
- TQ4 quantized models
- Bitwarden secrets

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/tools/browser_vault_tool.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
