# Contributing

Thanks for helping. Bug reports, retrieval and agent improvements, new
knowledge sources and new guard (prompt-injection) cases are all welcome.

## Set up

Follow the [Quickstart](README.md#quickstart): infrastructure with Docker
Compose, then the backend and the web app.

## Before you open a pull request

Run the [quality gates](README.md#quality-gates), the same checks CI runs:

```bash
cd threatrag/backend
ruff check app/ && mypy app/ && pytest tests/unit --cov=app --cov-fail-under=80
python -m app.scripts.run_guard_eval
cd ../web
npm run lint && npm run typecheck && npm test && npm run build
```

- Keep pull requests small and focused on one change.
- Add a test for every bug fix.
- **Retrieval, prompt or model changes must be measured** with
  `python -m app.scripts.run_eval`. Include the before and after scores.
- **Guard changes must be scored** with `python -m app.scripts.run_guard_eval`.
  Never tune rules on the `holdout` rows.

## Security issues

Do not open a public issue. See [SECURITY.md](SECURITY.md).
