## Summary

<Explain *why* this change is needed, the problem solved, and the expected impact.>

Closes #

## Changes

- 
- 

## Type of Change

- [ ] Bug fix (`fix`)
- [ ] New feature (`feat`)
- [ ] Refactor / cleanup (`refactor`)
- [ ] Documentation / rules (`docs`)
- [ ] CI / workflows / tooling (`ci` / `chore`)
- [ ] Breaking change (requires migration or config updates)

## Repository & Scope Impact

- [ ] Updates `AUDIT.md` (or confirmed no audit-tracked changes require updates)
- [ ] Updates `.env.example` / configuration defaults (if new settings or thresholds were added)
- [ ] Updates rules, agent instructions, or technical documentation (in English)
- [ ] Affects scheduled workflows / canary monitors / external integrations (Google Drive, JustETF, Yahoo Finance, Gemini)

## Verification & Quality Gates

- [ ] All applicable `make` quality targets were executed and passed locally

## Security & Data Isolation Checklist

- [ ] No credentials, API keys, OAuth tokens, webhooks, or personal financial data (`finances.db`, `snapshots/`, `reports/`, `input/`, `data/*.json`) included.
- [ ] All tests use mocks or ephemeral fixtures (`tmp_path` / `:memory:`) — no live external API calls.
- [ ] All code, docstrings, comments, and technical documentation are written in English with full type annotations.
- [ ] PR is focused on a single, well-scoped concern.
