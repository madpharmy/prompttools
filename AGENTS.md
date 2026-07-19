# prompttools Lab

## Purpose and sources

- This is an upstream-derived Python library and playground for prompt, model,
  vector-database, and experiment evaluation. It is not a production provider
  proxy or a place to store live prompts, responses, or API credentials.
- Use `pyproject.toml`, `setup.py`, `requirements.txt`, `CONTRIBUTING.md`, and
  `.github/workflows/ci.yml` for environment and verification truth.
- Library code lives in `prompttools/`; unit tests live in `test/`; examples and
  `examples/prompttests/` may require live third-party services.

## Environment and commands

- Use Python 3.10+ in a project-local environment and install with
  `python -m pip install -e .` plus the development/test tools required by CI.
- Run unit tests with `python -m pytest -v test`.
- Run lint with `python -m flake8 . --count --exit-zero --max-complexity=10 --max-line-length=120 --statistics`.
- Use pre-commit only when formatting changes are intended; hooks may rewrite
  files. Do not run the destructive `setup.py clean` command without checking
  its exact generated-file targets.

## Provider and telemetry boundary

- Set `SENTRY_OPT_OUT=1` for local development, tests, and automated evaluation
  unless Adam explicitly authorizes telemetry.
- Unit tests must not depend on live OpenAI, HegelAI, Hugging Face, Pinecone,
  Qdrant, Chroma, or other provider credentials. Mock provider calls by default.
- Treat example prompttests as potentially networked and billable. Do not run
  them, send prompts/data externally, or incur provider costs without explicit
  authorization and an allowlisted test payload.
- Never print, commit, log, fixture, or persist API keys, provider responses
  containing private data, or secret-bearing environment values.

## Verification

- Run the narrowest affected unit test, then `python -m pytest -v test` and the
  CI-equivalent flake8 command.
- Report provider integrations as unverified unless an explicitly authorized,
  bounded live check was performed.
