---
type: CommandRun
title: Verified kilo_usage.py session identity, free-model detection, and provider labels
description: Test run against ~/.hermes/scripts/kilo_usage.py
resource: agentmemory://observation/obs_mtydudo5_c548b6cdbe97
tags: ["kilo usage tracking", "session identity resolution", "free-model detection", "provider labels", "commandrun"]
timestamp: 2026-09-12T12:50:00.242445+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Ran a verification script against kilo_usage.py to confirm free-model detection, session identity resolution, provider labeling, and token retrieval. Kilocode sessions resolved correctly with model and token data; the simulated Nous session returned no data (None), indicating get_session_identity does not find that session file or it uses a different storage path. Provider labels mapped as expected.

## Facts
- is_free_model("stepfun/step-3.7-flash:free") returned True; is_free_model("kilo-auto/efficient") returned False
- Session cron_df2ba22a5941_20260912_031734 resolved to model=stepfun/step-3.7-flash:free, provider=kilocode, label=Kilo, tokens=42090/414
- Session 20260905_043042 (simulated Nous) resolved to model=None, provider=None, label=Nous, tokens=None/None — no session data found
- Session 20260911_132154_aa1192 resolved to model=kilo-auto/balanced, provider=kilocode, label=Kilo, tokens=71870/6162
- provider_label mapping: kilocode->Kilo, nous->Nous, llamacpp->Local, ollama-launch->Ollama, custom->Local, moa->MoA, empty->Unknown

## Concepts
- kilo usage tracking
- session identity resolution
- free-model detection
- provider labels

## Files
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
