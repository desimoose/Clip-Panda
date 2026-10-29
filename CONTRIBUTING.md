# Contributing to Clip Panda

Thanks for helping make creator tooling more open, useful, and a little more
fun.

## Before you start

1. Read the [README](README.md) and [self-hosting guide](docs/SELF_HOSTING.md).
2. Search existing issues and pull requests before opening a new one.
3. For a large change, open an issue first so the scope and API shape are clear.

## Local workflow

```bash
pnpm install
pnpm typecheck
pnpm test
```

Run `pnpm dev:web` for the web app and `pnpm dev:worker` for background jobs.

## Pull requests

- Keep changes focused and explain the user impact.
- Add or update tests for behavior changes.
- Update documentation when setup, environment variables, or product behavior changes.
- Do not add a paid tier, usage lock, telemetry requirement, or provider lock-in
  without an explicit project discussion.
- Do not include real user media, credentials, API keys, or generated personal data.

## Commit style

Use a short imperative subject, for example:

```text
Add local storage adapter documentation
Fix highlight export ordering
```

## Code of conduct

By participating, you agree to follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
