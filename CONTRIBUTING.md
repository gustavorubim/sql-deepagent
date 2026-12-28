# Contributing

Use a topic branch for changes. Review [the project overview](README.md) and [the full guide](docs/user-and-developer-guide.md) first. Keep PRs focused, describe the problem and verification, and use synthetic fixtures only. Document changes to commands, dependencies, configuration or output contracts.

## Local checks

Run from the repository root. CI uses Python 3.12, avoids live provider credentials and uses the same scoped checks:

```bash
uv sync --python 3.12 --no-editable
uv run --no-editable pytest -q tests/unit tests/integration -m 'not slow'
```

Do not include secrets, actual inbox/financial records, confidential documents, generated private outputs or broad unrelated refactors. Report any skipped checks and why. Live-provider quality is separate from deterministic checks.

The project explicitly declares MIT; preserve existing attributions and third-party terms.
