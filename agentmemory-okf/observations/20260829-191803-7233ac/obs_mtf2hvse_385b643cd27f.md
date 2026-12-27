---
type: CommandRun
title: Check hermes-agent install and locate quick command dispatch
description: Terminal diagnostic for hermes-agent 0.18.2 and search for quick_command/gateway dispatch
resource: agentmemory://observation/obs_mtf2hvse_385b643cd27f
tags: ["hermes-agent", "Python editable install", "quick_command dispatch", "site-packages grep", "commandrun"]
timestamp: 2026-08-30T00:24:44.074108+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 2
confidence: 1
---
# Summary

Ran a diagnostic to find where the hermes-agent package is installed and how quick commands are dispatched through the gateway. The package is installed in editable mode from /Users/davec/.hermes/hermes-agent, but the targeted grep searches found no hits in the miniconda site-packages path, so dispatch logic likely lives in the editable project directory rather than site-packages.

## Facts
- hermes-agent version is 0.18.2
- pip show reports installation location /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages with editable project location /Users/davec/.hermes/hermes-agent
- Importing hermes and printing os.path.dirname(hermes.__file__) produced no output
- Grep for gateway/quick command dispatch and quick_command across /opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages returned no matching files

## Concepts
- hermes-agent
- Python editable install
- quick_command dispatch
- site-packages grep

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages`

_Importance: 2 · Confidence: 1_
