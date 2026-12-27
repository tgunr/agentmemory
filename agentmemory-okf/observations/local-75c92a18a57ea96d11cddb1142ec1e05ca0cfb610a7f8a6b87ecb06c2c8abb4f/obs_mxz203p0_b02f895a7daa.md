---
type: CommandRun
title: Hermes environment and profile inspection
description: Terminal command checked Hermes env vars, binary location, and default profile.yaml
resource: agentmemory://observation/obs_mxz203p0_b02f895a7daa
tags: ["Hermes agent", "environment variables", "Hermes sandbox", "commandrun"]
timestamp: 2026-12-22T18:45:07.380663+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes runtime environment by grepping env vars for hermes/profile, locating the hermes binary, and attempting to read the default profile.yaml. The output shows an active Hermes agent session configured through environment variables, with the hermes binary present but no default profile.yaml file. This indicates Hermes is running in a local/sandboxed mode using env-based configuration rather than a profile file.

## Facts
- Terminal command exited with code 0 in 1201ms with no error
- Numerous HERMES_* environment variables are set, including HERMES_AGENT=true, HERMES_EXEC_ASK=1, HERMES_MEDIA_TRUST_RECENT_FILES=1, HERMES_REDACT_SECRETS=true
- Hermes binary exists at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Default profile file /home/davec/.hermes/profiles/default/profile.yaml does not exist
- User is davec; HERMES_HOME=/home/davec/.hermes; PWD=/home/davec/.hermes
- Secrets HERMES_LOCAL_PASSWORD and HERMES_SESSION_KEY are redacted as ***
- Container images TERMINAL_DAYTONA_IMAGE and TERMINAL_DOCKER_IMAGE are nousresearch/hermes-sandbox:desktop

## Concepts
- Hermes agent
- environment variables
- Hermes sandbox

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/home/davec/.hermes/profiles/default/profile.yaml`

_Importance: 5 · Confidence: 1_
