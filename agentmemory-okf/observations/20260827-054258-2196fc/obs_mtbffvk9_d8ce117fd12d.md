---
type: CommandRun
title: Hermes config secret literal leak scan found 104 exposed substrings
description: Python script scanned global + profile configs for hardcoded secrets
resource: agentmemory://observation/obs_mtbffvk9_d8ce117fd12d
tags: ["secret scanning", "配置泄露 / configuration leakage", "credential exposure", "Hermes CLI config", "commandrun"]
timestamp: 2026-08-27T11:16:00.613694+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 8
confidence: 1
---
# Summary

A Python script was executed to scan Hermes configuration files for hardcoded secret literals after environment variable expansion. Every configuration file (global and all profiles) contained multiple leaked secrets, totaling 104 exposed substrings across 10 config files, indicating widespread credential exposure in Hermes configs.

## Facts
- Scanned /Users/davec/.hermes/config.yaml and all /Users/davec/.hermes/profiles/*/config.yaml files
- Used hermes_cli.config._expand_env_vars and read_user_config_raw to expand configs before checking
- GLOBAL config had 12 secret-literal leaks; ai/cc/ollama/ranch/shop had 10 each; default had 9; develop/personal/systems had 11 each
- Total literal secret substrings surviving in expanded configs: 104
- Leaked patterns included b2b4309e722f, BSAypBBMb1m4, ATATT3xFfGF0, c1e08b317a87, pvcuDNoJp3, cfat_dn2A9, pmn2213, eyJhbG, AIzaSyANi1, sk-lIR, xai-EOfx, sk-or-
- Exit code 0, no error output

## Concepts
- secret scanning
- 配置泄露 / configuration leakage
- credential exposure
- Hermes CLI config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 8 · Confidence: 1_
