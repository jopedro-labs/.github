# jopedro-labs

Personal projects organization — financial management systems, market data scrapers/clients, shared Python utilities, and quantitative automation tooling.

## Projects

| Repository | Stack | Description |
|:---|:---|:---|
| [core-lib](https://github.com/jopedro-labs/core-lib) | ![Python 3.10+](https://img.shields.io/badge/python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white) ![Version](https://img.shields.io/badge/version-0.1.1-58a6ff?style=flat-square) ![CI](https://github.com/jopedro-labs/core-lib/actions/workflows/ci.yml/badge.svg?branch=main) ![Monitor GDrive API](https://github.com/jopedro-labs/core-lib/actions/workflows/gdrive_bot.yml/badge.svg) <br /> ![Linter](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=python&logoColor=white) ![Type Check](https://img.shields.io/badge/types-mypy%20strict-2A6DB2?style=flat-square&logo=python&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![GNU Make](https://img.shields.io/badge/env-GNU%20Make-active?style=flat-square&logo=gnu-make&logoColor=white) ![MIT License](https://img.shields.io/badge/license-MIT-607D8B?style=flat-square) | Shared Python support library providing logging, safe file I/O, Google Drive v3 and Discord clients, an autonomous AI quality/gap evaluation utility, and automated CI/CD & release workflows. |
| [finances-data](https://github.com/jopedro-labs/finances-data) | ![Python 3.11+](https://img.shields.io/badge/python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white) ![Version](https://img.shields.io/badge/version-0.1.0-58a6ff?style=flat-square) ![Test JustETF Client](https://github.com/jopedro-labs/finances-data/actions/workflows/just_etf_bot.yml/badge.svg) ![Monitor Yahoo Finance API](https://github.com/jopedro-labs/finances-data/actions/workflows/yahoo_bot.yml/badge.svg) <br /> ![Linter](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=python&logoColor=white) ![Type Check](https://img.shields.io/badge/types-mypy%20strict-2A6DB2?style=flat-square&logo=python&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![GNU Make](https://img.shields.io/badge/env-GNU%20Make-active?style=flat-square&logo=gnu-make&logoColor=white) ![MIT License](https://img.shields.io/badge/license-MIT-607D8B?style=flat-square) | Market data library and canary monitoring suite with a JustETF scraper, Yahoo Finance client, immutable domain models (`data.models`), scheduled health checks, and AI quality gap evaluation. |
| [finances-manager](https://github.com/jopedro-labs/finances-manager) | ![Python 3.13+](https://img.shields.io/badge/python-3.13+-3776AB?style=flat-square&logo=python&logoColor=white) ![Version](https://img.shields.io/badge/version-0.1.0-58a6ff?style=flat-square) ![CI Workflow](https://github.com/jopedro-labs/finances-manager/actions/workflows/ci.yml/badge.svg?branch=main&style=flat-square&logo=github&label=CI) ![SQLite](https://img.shields.io/badge/database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Google Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=flat-square&logo=googledrive&logoColor=white) <br /> ![Linter](https://img.shields.io/badge/linter-Ruff-000000?style=flat-square&logo=python&logoColor=white) ![Type Check](https://img.shields.io/badge/types-mypy%20strict-2A6DB2?style=flat-square&logo=python&logoColor=white) ![Security](https://img.shields.io/badge/security-Bandit-black?style=flat-square) ![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![GNU Make](https://img.shields.io/badge/env-GNU%20Make-active?style=flat-square&logo=gnu-make&logoColor=white) ![MIT License](https://img.shields.io/badge/license-MIT-607D8B?style=flat-square) | Investment portfolio manager combining XTB screenshot extraction via Gemini Vision, SQLite persistence (`data/finances.db`), deterministic quality/exposure/projection pipelines, `analyst` and `reporter` agents, and Markdown/HTML report generation. |

### `core-lib` Modules & Workflows

* 📊 **`core_lib.logger`:** ANSI-colored terminal logger (`logger` / `get_logger()`) with timestamps for operational logs across library modules and automation scripts.
* 📁 **`core_lib.file_utils`:** Safe file-reading helper (`load_file_content`) that returns a string without raising on missing or unreadable files.
* ☁️ **`core_lib.gdrive`:** Google Drive API v3 client (`GDriveService`) supporting OAuth2 credentials/tokens, folder verification, uploads/downloads, backups, sync, and automated Discovery monitoring (`gdrive_bot.yml` with deterministic diffs, Gemini advisor, and state tracking in `bot-state`).
* 💬 **`core_lib.discord`:** Notification client (`DiscordNotifier`) supporting Bot API channel targeting and Webhook URLs with HTTP 429 rate-limit handling.
* 🛡️ **Quality Evaluation & Release CI:** On-demand `scripts/quality_eval_agent.py` (`make quality-eval-agent`) governed by `QUALITY_AGENT.MD`, alongside `ci.yml` (`ruff`, `mypy --strict`, `pytest`, `validate-audit-sync`) and `publish.yml` (PyPI OIDC release).

### `finances-data` Modules & Canary Monitors

* 🔍 **`finances_data.just_etf`:** JustETF scraper (`JustETFClient`) fetching ETF holdings, sector/country breakdowns, TER, and fund metadata with multi-level DOM fallbacks and retry/backoff handling.
* 📈 **`finances_data.yahoo_finance`:** `yfinance` client (`YahooFinanceClient`) for quotes, stock fundamentals, and ETF market metrics with typed schemas and value sanitization.
* 🧱 **`data.models` & Shared Constants:** Immutable dataclasses (`frozen=True, slots=True`) enforcing domain invariants (`Quotation`, `Holding`, `SectorExposure`, `CountryExposure`, `ETFMarketData`, `StockDetails`, `ETFDetails`) plus normalization constants in `data/common/constants.py`.
* 🩺 **Scheduled Canaries & Quality Audit:** Weekly Thursday health checks (`just_etf_bot.yml` and `yahoo_bot.yml`) with Discord alerts and error logs, `scripts/quality_eval_agent.py`, and `AUDIT.md` synchronization checks.

### `finances-manager` Pipelines & Agents

* 📸 **Snapshot Pipeline:** Extracts positions from XTB screenshots via Gemini Vision, reconciles active holdings (`quantity > 0`) and equity/cash rules, persists to SQLite (`data/finances.db`), and syncs with Google Drive.
* ⚖️ **Quality & Analytics Pipelines:** Generates deterministic reports in `reports/` for fundamental tiers (`make quality`), scoring, policy exposure limits (`60%` country, `50%` tech, `20%` other sectors, `15%` single company), and allocation gaps (`make analysis`), historical metrics/drawdowns (`make dashboard`), and 10/20/30-year projections (`make projections`).
* 📝 **Decision Report & Agents:** Synthesizes consolidated Markdown or HTML reports (`make report` / `make report-html`) grounded in prerequisite reports and governed by `data/rules.md`, `analyst`, and `reporter` agents.
* 🔒 **Local Data Isolation:** Keeps personal financial data, databases, snapshots, reports, broker screenshots, secrets, and `.env` excluded from Git.

## About

Personal engineering organization focused on Python automation, financial data pipelines, quantitative portfolio tooling, and strict CI/CD quality gates across repositories.

---

Developed and maintained by **João Pedro** ([@JoPedro15](https://github.com/JoPedro15)).

> *Fueled by Espresso, CrossFit WODs, and powered by Gemini AI.* ☕🏋️‍♂️🤖
