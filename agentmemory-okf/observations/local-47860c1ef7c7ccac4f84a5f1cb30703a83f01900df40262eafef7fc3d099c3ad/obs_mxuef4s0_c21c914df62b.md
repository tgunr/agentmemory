---
type: CommandRun
title: Explored Hermes docs for API_SERVER_KEY references
description: Terminal command listed user-guide docs and searched API_SERVER_KEY/api_server references
resource: agentmemory://observation/obs_mxuef4s0_c21c914df62b
tags: ["API server key", "Hermes documentation", "configuration", "environment variables", "commandrun"]
timestamp: 2026-12-19T12:33:53.136041+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 3
confidence: 1
---
# Summary

A read-only terminal investigation checked the Hermes documentation tree for API_SERVER_KEY usage and config references. It identified the relevant English and Chinese user-guide docs and environment-variable reference, while confirming no existing api_server setting in the local config file.

## Facts
- Listed contents of /home/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/ including features/, messaging/, secrets/, and files like api-server related docs, bot-mode.md, docker.md, configuration.mdx.
- Grep found API_SERVER_KEY references in apps/docs/content/en/user-guide/features/api-server.md, apps/docs/content/en/user-guide/bot-mode.md, apps/docs/content/en/user-guide/docker.md, apps/docs/content/en/user-guide/messaging/matrix.md, and apps/docs/content/en/user-guide/messaging/open-webui.md.
- Grep also found API_SERVER_KEY in Chinese docs under apps/docs/content/zh-Hans/user-guide/, including features/api-server.md, bot-mode.md, docker.md, features/subscription-proxy.md, messaging/matrix.md, and messaging/open-webui.md.
- Reference doc apps/docs/content/reference/environment-variables.md also matched API_SERVER_KEY.
- Grep of ~/.hermes/config.yaml for api_server returned no matches.

## Concepts
- API server key
- Hermes documentation
- configuration
- environment variables

## Files
- `apps/docs/content/en/user-guide/features/api-server.md`
- `apps/docs/content/en/user-guide/bot-mode.md`
- `apps/docs/content/en/user-guide/docker.md`
- `apps/docs/content/en/user-guide/messaging/matrix.md`
- `apps/docs/content/en/user-guide/messaging/open-webui.md`
- `apps/docs/content/zh-Hans/user-guide/features/api-server.md`
- `apps/docs/content/zh-Hans/user-guide/bot-mode.md`
- `apps/docs/content/zh-Hans/user-guide/docker.md`
- `apps/docs/content/zh-Hans/user-guide/features/subscription-proxy.md`
- `apps/docs/content/zh-Hans/user-guide/messaging/matrix.md`
- `apps/docs/content/zh-Hans/user-guide/messaging/open-webui.md`
- `apps/docs/content/reference/environment-variables.md`

_Importance: 3 · Confidence: 1_
