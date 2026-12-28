# Variance Analysis Agent (Deep Agent Runtime)

An experimental script-first SQLite variance-analysis agent. It investigates synthetic financial anomalies using read-only SQL, follows explicit lineage, and emits confidence-scored findings, evidence, audit logs, and reports.

## Explore locally

Requires Python 3.11–3.13 and [uv](https://docs.astral.sh/uv/). From the checkout:

```bash
uv sync --python 3.12 --no-editable
uv run python scripts/run_deep_agent.py --seed --seed-only
uv run pytest -q tests/unit tests/integration -m "not slow"
```

The documented seed path generates a deterministic synthetic warehouse (eight analytical tables and the seed manifest); use a fresh local checkout. Unit and integration tests exercise the local SQL/query and lineage layers. Live model execution needs credentials; the local tests are not evidence of live Gemini quality.

To perform a live analysis, configure Gemini credentials locally and follow the [run and configuration guide](docs/user-and-developer-guide.md#how-to-run). Do not commit credentials or real source data. SQL execution is intended to be bounded and read-only. Never use this research tool as a substitute for independent finance validation.

## Documentation

- [Full user and developer guide](docs/user-and-developer-guide.md): command reference, synthetic warehouse, architecture, output formats and seeded anomalies.
- [Technical background](DEEP_ENGINE_TECHNICAL_BACKGROUND.md), [specification](SPEC.md), and [migration](migration.md).
- [Contributing](CONTRIBUTING.md), [security](SECURITY.md), and [MIT license](LICENSE).

The [sql-da](https://github.com/gustavorubim/sql-da) repository demonstrates a different synthetic financial model and deterministic demo CLI. These are separate research variants, not guaranteed interchangeable.
