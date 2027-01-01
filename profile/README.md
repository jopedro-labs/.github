# jopedro-labs

Personal engineering organization focused on Python automation, financial data pipelines,
quantitative portfolio tooling, repository governance, workflow orchestration, and strict
CI/CD quality gates.

## Projects

| Repository | Overview |
|:---|:---|
| [**core-services**](https://github.com/jopedro-labs/core-services) | Shared Python support library (`core_services`) for logging, safe file I/O, config resolution, Google Drive, Gmail, Discord, and Gemini integrations, plus discovery diffing and local monitoring utilities. |
| [**finances-services**](https://github.com/jopedro-labs/finances-services) | Financial market data client library (`finances_services`) with JustETF scraping, Yahoo Finance wrappers, immutable domain models, canary health checks, and quality evaluation tooling. |
| [**portfolio-manager**](https://github.com/jopedro-labs/portfolio-manager) | Portfolio pipeline (`portfolio_manager`) combining multimodal extraction, SQLite persistence, deterministic quality/exposure analytics, decision reports, and Google Drive sync. |
| [**the-architect**](https://github.com/jopedro-labs/the-architect) | Deterministic governance rules, agent roles, boot-hook guardrails, reusable skills, and review/audit contracts for AI-assisted repositories. |
| [**the-sentinel**](https://github.com/jopedro-labs/the-sentinel) | Deterministic, local-first governance engine (`the_sentinel`) for `pyproject.toml` and `Makefile` drift detection plus static quality, dependency, and secret reporting (`AuditReportV1`). |

## Architecture Highlights

- **Standard Baseline:** Python 3.14+, Ruff, `mypy --strict`, `pytest`, Bandit, `pip-audit`, and
  pinned Gitleaks checks across repositories.
- **Shared Foundations:** Centralized logging, config resolution, and service clients in
  `core-services` (`[REDACTED]` credential hygiene).
- **Market Data Layer:** Immutable models and scraping/API clients in `finances-services`
  integrated with `core-services`.
- **Portfolio Tooling:** Snapshot ingestion, SQLite analytics, and reporting in
  `portfolio-manager` built on `core-services` and `finances-services`.
- **Agent Governance:** Decoupled read-only rules, roles, skills, and fail-closed boot-hook
  guardrails in `the-architect`.
- **Governance & CI:** Baseline drift checks and audits via `the-sentinel`, paired with
  SHA-pinned GitHub Actions and Gitleaks verification.

## Governance & Policies

- [Security Policy](https://github.com/jopedro-labs/.github/blob/main/SECURITY.md)
- [Privacy Policy](https://github.com/jopedro-labs/.github/blob/main/PRIVACY.md)
  ([HTML](https://jopedro-labs.github.io/.github/privacy.html))
- [Contributing Guidelines](https://github.com/jopedro-labs/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/jopedro-labs/.github/blob/main/CODE_OF_CONDUCT.md)
- [License (MIT)](https://github.com/jopedro-labs/.github/blob/main/LICENSE)

---

Developed and maintained by **João Pedro** ([@JoPedro15](https://github.com/JoPedro15)).

> *Fueled by Espresso, CrossFit WODs, and powered by Gemini AI.* ☕🏋️‍♂️🤖
