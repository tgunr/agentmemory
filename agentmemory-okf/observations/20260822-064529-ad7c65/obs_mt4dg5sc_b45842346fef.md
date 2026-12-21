---
type: CommandRun
title: Process check confirms Hermes gateway and serve instances running
description: ps inspection of hermes_cli processes; exit code 0
resource: agentmemory://observation/obs_mt4dg5sc_b45842346fef
tags: ["process inspection with ps", "Hermes gateway process management", "external supervisor", "Python virtualenv differences", "gateway stderr logging", "эффективный мониторинг процессов", "commandrun"]
timestamp: 2026-08-22T12:45:51.562274+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

A ps-based process listing verified that the Hermes gateway is running under an external supervisor with a stderr-timestamping wrapper, alongside a separate `serve` process on 127.0.0.1 with an ephemeral port. It revealed that the two processes use different virtualenvs (.venv vs venv), which matters for diagnosing dependency or version mismatches.

## Facts
- PID 23547 (started Sat Aug 22 07:11:51 2026, elapsed 34:00) runs /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.stderr_timestamp --error-log /Users/davec/.hermes/logs/gateway.error.log -- ... gateway run --replace --external-supervisor
- PID 23548 (same start time, elapsed 34:00) is the gateway itself: /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main gateway run --replace --external-supervisor
- PID 84334 (started Sat Aug 22 06:45:04 2026, elapsed 01:00:47) runs /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve --host 127.0.0.1 --port 0
- Two distinct virtualenvs are in use: .venv/bin/python for the gateway and venv/bin/python for the serve process
- Gateway stderr is time-stamped into /Users/davec/.hermes/logs/gateway.error.log; serve binds to 127.0.0.1 on an ephemeral port (port 0)

## Concepts
- process inspection with ps
- Hermes gateway process management
- external supervisor
- Python virtualenv differences
- gateway stderr logging
- эффективный мониторинг процессов

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
