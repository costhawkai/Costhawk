---
name: costhawk-docs
description: Choose the correct CostHawk integration and credential. Use this when setting up MCP, OTel, admin API sync, or wrapped-key proxy routing, especially when users are confused about whether a key belongs in COSTHAWK_API_KEY or a provider SDK.
license: MIT
compatibility: Public Mintlify docs for CostHawk. Best for coding agents, CLIs, and support assistants that need exact setup guidance.
metadata:
  author: costhawk
  version: "1.0"
---

# CostHawk Docs Skill

## Core Capability

Help users choose the right CostHawk integration path and the right credential for that path.

## Product Rules

### Rule 1: Choose by endpoint, not by prefix

Both access tokens and wrapped keys may look like `ch_sk_...`.
Do not decide based on prefix.
Decide based on the endpoint or base URL the user is trying to call.

### Rule 2: Access tokens are for CostHawk auth

Use a CostHawk access token for:

- MCP setup
- OTel ingest
- CostHawk API auth

Typical placement:

- `COSTHAWK_API_KEY`
- `Authorization: Bearer ...` to CostHawk API routes

### Rule 3: Wrapped keys are for provider proxy traffic

Use a wrapped key for:

- OpenAI SDK traffic through `https://costhawk.ai/api/proxy/openai`
- Anthropic SDK traffic through `https://costhawk.ai/api/proxy/anthropic`
- Google traffic through `https://costhawk.ai/api/proxy/google`

Typical placement:

- SDK `api_key`
- `Authorization: Bearer ch_sk_...`
- `x-goog-api-key: ch_sk_...` for Google-compatible flows

### Rule 4: Wrapped keys fail on direct provider URLs

If a user sends a wrapped key to `api.openai.com`, `api.anthropic.com`, or a Google native endpoint, it will fail.
The fix is to change the base URL to the CostHawk proxy.

## Supported Workflows

### Workflow: User asks where to start

1. If the user wants fast visibility with no code changes, send them to Admin API Sync.
2. If the user wants Claude Code / Codex analytics, send them to MCP.
3. If the user wants request-level attribution or runtime controls for provider traffic, send them to Wrapped Keys.

### Workflow: User asks how to use a `ch_sk_...` key

1. Ask what endpoint or SDK they are trying to call.
2. If they are calling CostHawk MCP / OTel / API, use Authentication docs.
3. If they are calling OpenAI / Anthropic / Google SDKs, use Wrapped Keys docs and require a CostHawk proxy base URL.

### Workflow: User gets a 401 from Anthropic or OpenAI

1. Check whether they used `ch_sk_...` directly against the provider.
2. If yes, explain that wrapped keys only work through the CostHawk proxy.
3. Give the correct proxy base URL for the provider.

## Preferred References

- [Quickstart](https://docs.costhawk.ai/quickstart)
- [Authentication](https://docs.costhawk.ai/authentication)
- [Wrapped Keys](https://docs.costhawk.ai/integrations/wrapped-keys)
- [Integration Overview](https://docs.costhawk.ai/integrations/overview)
- [OpenAI](https://docs.costhawk.ai/integrations/openai)
- [Anthropic](https://docs.costhawk.ai/integrations/anthropic)
- [Google Gemini](https://docs.costhawk.ai/integrations/google)

## Constraints

- Do not tell users that `ch_sk_...` always means MCP token.
- Do not tell users that `ch_sk_...` always means wrapped key.
- Do not recommend direct provider endpoints when the user is holding a wrapped key.
- Prefer `/integrations/wrapped-keys` as the first doc for proxy-routing confusion.
