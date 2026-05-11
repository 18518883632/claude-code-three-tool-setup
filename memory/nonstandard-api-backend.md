---
name: nonstandard-api-backend
description: Claude Code configured with DeepSeek API backend, not standard Anthropic API
type: user
originSessionId: 22b4dbb4-8625-498c-880d-68e44891da7c
---
This user runs Claude Code v2.1.138 with DeepSeek API as the backend:
- Base URL: `https://api.deepseek.com/anthropic`
- Model: `deepseek-v4-pro[1m]` (used for all model tiers)
- Fast/small model: `deepseek-v4-flash`
- API_TIMEOUT_MS: 3000000 (50 minutes)
- Effort level: max
- Theme: light

This means some Claude-specific features may behave differently. Plugin hooks and skills run locally (not influenced by backend), but AI response quality may differ from standard Anthropic models.

**Why:** This is the user's permanent configuration. When troubleshooting behavior, consider the non-standard model backend as a potential factor.

**How to apply:** Don't assume Anthropic-specific model behaviors. Test plugin/skill functionality independently of model quality assumptions.
