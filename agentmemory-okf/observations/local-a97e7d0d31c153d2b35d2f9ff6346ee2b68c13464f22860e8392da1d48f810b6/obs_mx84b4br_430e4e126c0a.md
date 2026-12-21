---
type: CommandRun
title: Diagnose pip install failure in virtualenv on remote host
description: SSH to 10.1.2.1: pip.conf forces --user, blocking ezdxf/matplotlib install into /opt/panelrender-venv
resource: agentmemory://observation/obs_mx84b4br_430e4e126c0a
tags: ["pip configuration pip.conf", "virtualenv installation", "--user install conflict", "SSH remote troubleshooting", "pip troubleshooting", "commandrun"]
timestamp: 2026-12-03T22:19:53.895172+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 6
confidence: 1
---
# Summary

The root cause of the failed package installation in /opt/panelrender-venv is the global /etc/pip.conf setting `user = yes`, which makes pip attempt a `--user` install that is invalid inside a virtualenv. The previous retry only removed the PIP_USER environment variable, which did not override the config file. The next step is to override the config (e.g., PIP_CONFIG_FILE=/dev/null, `--no-user`, or edit /etc/pip.conf / add a venv-level config) before retrying ezdxf and matplotlib.

## Facts
- Ran via SSH to root@10.1.2.1; tool name "terminal"; duration 10333 ms; is_error false.
- `env | grep -i pip` produced no output, so no PIP_* environment variables were set before checking config.
- /etc/pip.conf exists and contains: [install] / user = yes / break-system-packages = true.
- No pip.conf found at /root/.config/pip/pip.conf or /root/.pip/pip.conf (both cat calls silent).
- Retry with `env -u PIP_USER` failed: "ERROR: Can not perform a '--user' install. User site-packages are not visible in this virtualenv."
- The target install command was `/opt/panelrender-venv/bin/pip install --quiet ezdxf matplotlib | tail -8`; overall exit_code reported 0 only because of the pipe to tail.
- Unsetting PIP_USER was insufficient because the `user = yes` setting comes from /etc/pip.conf, not an env var.

## Concepts
- pip configuration pip.conf
- virtualenv installation
- --user install conflict
- SSH remote troubleshooting
- pip troubleshooting

## Files
- `/etc/pip.conf`
- `/root/.config/pip/pip.conf`
- `/root/.pip/pip.conf`
- `/opt/panelrender-venv/bin/pip`

_Importance: 6 · Confidence: 1_
