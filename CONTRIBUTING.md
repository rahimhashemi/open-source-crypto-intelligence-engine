# Contributing

Open an issue for significant architecture, schema or exchange-adapter changes. Keep the current ingestion scope and module boundaries explicit.

## Development

Use JDK 21, Maven 3.9.x and Docker for PostgreSQL Testcontainers:

```sh
mvn -B -ntp clean verify
```

See the [README](README.md) for local setup and API examples. Add regression tests for validation, duplicate ingestion, concurrency and provider errors as relevant. Use local fake provider responses rather than live exchange calls in CI. Preserve decimal precision and UTC timestamps; add new Flyway migrations rather than modifying applied ones.

## Pull requests

Keep changes focused, document API or schema changes, and report actual test results and limitations. Never commit credentials or redistribute provider data without permission. Do not expose the unauthenticated development sync endpoint publicly.
