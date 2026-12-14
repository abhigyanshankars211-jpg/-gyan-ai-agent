# GYAN AI Integration Plan

## Goal

Build GYAN AI as a branded assistant on top of the Hermes Agent runtime while retaining the upstream Hermes code and license notices. The existing separate `-gyan-ai` Qwen/FastAPI starter remains untouched.

## Repository strategy

- Upstream fork: `abhigyanshankars211-jpg/-gyan-ai-agent`
- Integration branch: `gyan-ai-integration`
- Upstream baseline: `main`
- Do not overwrite upstream files wholesale.
- Keep Nous Research copyright and MIT license notices.
- Do not reuse Nous Research OAuth client IDs, API keys, or other credentials.

## Architecture

1. **Hermes Agent runtime** — retain the existing agent loop, tool orchestration, session handling, and safety/approval mechanisms.
2. **Model adapter** — configure Hermes to use a user-owned OpenAI-compatible endpoint. First target is the separate GYAN Qwen inference API; no model weights are copied into this repository.
3. **GYAN identity layer** — add a separately maintained system prompt/personality configuration for Hindi, English, and Hinglish. Do not patch upstream core prompts until extension points are confirmed.
4. **Memory** — begin with Hermes' existing memory/session facilities. Evaluate the Colab Google Drive prototype separately; do not assume it is production-safe or automatically compatible.
5. **Skills and tools** — add GYAN-specific skills as separate files/plugins, with explicit permission boundaries for terminal, web, messaging, and scheduled actions.
6. **Android/API surface** — expose a narrow authenticated API only after the CLI/runtime integration is tested. Never expose provider secrets in the Android client.

## Verified findings from the current fork

- `pyproject.toml` declares package `hermes-agent`, Python `>=3.11,<3.15`, and MIT licensing.
- `agent/agent_init.py` is an ordered initialization orchestrator. Its phase order is load-bearing; avoid invasive edits there.
- `agent/agent_init_params.py` carries the model parameter through initialization.
- `agent/agent_init_ollama.py` has Ollama-specific local-server context-window handling.
- `agent/agent_init_memory_provider.py` resolves optional memory providers and reports unavailable providers.
- `README.md` documents provider selection with `hermes model` and support for custom endpoints.
- `LICENSE` preserves the upstream MIT notice and explicitly warns forks not to reuse Nous Research's Google OAuth client.

## Implementation sequence

### Phase A — configuration-only proof
1. Confirm Hermes CLI installation/runtime requirements in the target environment.
2. Configure a dedicated custom OpenAI-compatible provider endpoint pointing to the GYAN inference API.
3. Use a non-production test key stored only in environment/config secrets.
4. Verify a simple text response, Hindi/English/Hinglish prompts, streaming, and tool-free operation.

### Phase B — GYAN identity and memory
1. Add a GYAN-owned personality/system prompt through supported configuration hooks.
2. Test session continuity and memory behavior independently.
3. Decide whether the Colab Drive memory prototype should be replaced by Hermes-native memory or integrated through a supported provider.

### Phase C — tools and service
1. Enable only required tools; keep destructive/shell actions approval-gated.
2. Add authentication, rate limiting, request limits, and secret management to any API gateway.
3. Test Android client integration after backend stability.

## Acceptance checks

- Upstream `main` remains unchanged.
- Integration work is isolated to this branch.
- No API keys, OAuth secrets, personal data, or model weights are committed.
- Qwen endpoint works without changing Hermes core initialization.
- Tests cover provider connectivity, error handling, language behavior, and memory isolation.

## Current status

Planning and source inspection only. No runtime integration or model inference has been executed yet.
