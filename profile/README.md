# jopedro-labs

Personal engineering organization focused on Python automation, financial data pipelines,
quantitative portfolio tooling, longitudinal market intelligence, repository governance,
workflow orchestration, and strict CI/CD quality gates.

## Projects

All project repositories listed below are private; links are intentionally omitted.

| Repository | Stack | Overview |
|:---|:---|:---|
| **core-lib** *(private)* | ![Python 3.14+](https://img.shields.io/badge/python-3.14+-3776AB?style=flat-square&logo=python&logoColor=white) ![Ruff](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=ruff&logoColor=white) ![mypy](https://img.shields.io/badge/types-mypy%20strict-2A6DB2?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) | Shared Python support library for logging, safe file I/O, config resolution, Google Drive, Gmail, Discord, and Gemini integrations, plus discovery diffing and quality evaluation utilities. |
| **finances-data** *(private)* | ![Python 3.13+](https://img.shields.io/badge/python-3.13+-3776AB?style=flat-square&logo=python&logoColor=white) ![Ruff](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=ruff&logoColor=white) ![mypy](https://img.shields.io/badge/types-mypy%20strict-2A6DB2?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) | Market data library with JustETF and Yahoo Finance clients, immutable domain models, automated health checks, and CI quality gates. |
| **finances-manager** *(private)* | ![Python 3.14+](https://img.shields.io/badge/python-3.14+-3776AB?style=flat-square&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Google Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=flat-square&logo=googledrive&logoColor=white) ![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) | Portfolio pipeline combining multimodal extraction, SQLite persistence, deterministic quality/exposure analytics, decision reports, and cloud sync. |
| **gmail-workflow-manager** *(private)* | ![Python 3.14+](https://img.shields.io/badge/python-3.14+-3776AB?style=flat-square&logo=python&logoColor=white) ![Gmail API](https://img.shields.io/badge/Gmail_API-EA4335?style=flat-square&logo=gmail&logoColor=white) ![Ruff](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=ruff&logoColor=white) | Declarative Gmail workflow tool for label reconciliation, inbox triage safeguards, non-destructive cleanup, and automated reporting. |
| **repo-sentinel** *(private)* | ![Python 3.14+](https://img.shields.io/badge/python-3.14+-3776AB?style=flat-square&logo=python&logoColor=white) ![Ruff](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=ruff&logoColor=white) ![mypy](https://img.shields.io/badge/types-mypy%20strict-2A6DB2?style=flat-square&logo=python&logoColor=white) ![Bandit](https://img.shields.io/badge/security-Bandit-D97706?style=flat-square&logo=python&logoColor=white) | Local-first governance engine for `pyproject.toml` and `Makefile` drift detection plus static quality and security reporting (`AuditReportV1`). |
| **the-oracle** *(private)* | ![Python 3.14+](https://img.shields.io/badge/python-3.14+-3776AB?style=flat-square&logo=python&logoColor=white) ![Google Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=flat-square&logo=googledrive&logoColor=white) ![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) | Deterministic portfolio context consolidation, 4-tier bounded memory pyramid, LanceDB longitudinal store, and 7-tag signal ingestion (Phases 1-4). |
| **desktop-system-audit** *(private)* | ![Python 3.14+](https://img.shields.io/badge/python-3.14+-3776AB?style=flat-square&logo=python&logoColor=white) ![Linux](https://img.shields.io/badge/platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black) | Deterministic Linux integrity auditing and alerting framework (high-level overview only). |

## Architecture Highlights

- **Shared Foundations:** Centralized logging, config resolution, and API clients in `core-lib` (`[REDACTED]` credential hygiene).
- **Financial Intelligence:** End-to-end flow from `finances-data` and `finances-manager` into `the-oracle` for longitudinal reasoning.
- **Governance & Automation:** Drift checks (`repo-sentinel`), declarative triage (`gmail-workflow-manager`), and reproducible CI gates.

---

Developed and maintained by **João Pedro** ([@JoPedro15](https://github.com/JoPedro15)).

> *Fueled by Espresso, CrossFit WODs, and powered by Gemini AI.* ☕🏋️‍♂️🤖