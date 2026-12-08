# AGENTS.md

This file provides guidance to AI coding agents working with code in this repository.

## What this is

`let-me-in` is a small Node.js CLI (published to npm as `@chaseconey/let-me-in`, run via `npx`) that interactively walks the user through ECS cluster → service → task → container and then runs `aws ecs execute-command ... --interactive` to open a shell via SSM Session Manager. With `--print` it outputs the command instead of executing it.

## Commands

```bash
npm test                                  # run all Jest tests
npm test -- src/prompts.test.js           # run a single test file
npm test -- -t "name of test"             # run tests matching a name
npm test -- --coverage                    # coverage (what CI uploads to Codecov)
npm run test:watch
node src/index.js -r us-west-2 --print    # run the CLI locally
```

There is no build step and no linter configured. The package is pure ESM (`"type": "module"`), so Jest is invoked with `--experimental-vm-modules` and no transform. CI tests on Node 22, 24, and 26.

## Architecture

- `src/index.js` — entry point / bin. Parses flags with yargs, sets `AWS_REGION` and `AWS_PROFILE` env vars, runs prerequisite checks (skipped with `--print`), then chains the prompts. Any flag (`-c`, `-s`, `--container`) short-circuits its prompt. Everything runs at module top level (top-level `await`, `process.exit`), so this file is not imported by tests.
- `src/prompts.js` — one `prompt*` function per level, each calling the AWS SDK v3 `ECSClient` and then a shared `searchableSelect` (`@inquirer/search`). It auto-selects when there is only one task or one container. A selected task without `enableExecuteCommand` prints an error and calls `process.exit(1)`. The `ECSClient` is created at module load, before `index.js` sets the region and profile env vars. This works only because the SDK reads them lazily, so keep that config in env vars rather than passing it to the client.
- `src/prerequisites.js` — checks that `aws` and the Session Manager plugin are installed by spawning the commands. A successful result is cached for one week in `~/.cache/let-me-in/prerequisites-cache.json`. It also holds the user-facing error messages.

## Testing conventions

Tests use ESM mocking: `jest.unstable_mockModule(...)` must be called **before** the module under test is loaded with a top-level `await import(...)`. Mocked modules include `child_process`, `fs`, `os`, `path`, `@aws-sdk/client-ecs` (a mock `ECSClient` whose `send` is a `jest.fn()`), and `@inquirer/search`. `process.exit` is stubbed with `jest.spyOn`.

## Releases

Releases are fully automated by semantic-release on push to `main`. It bumps the version, updates the changelog, publishes to npm, and creates the GitHub release. Commit messages must follow Conventional Commits (`feat:`, `fix:`, `chore:` …) because they determine the version bump. Do not bump `package.json` versions by hand.

The npm package uses trusted publishing. Its npm settings must authorize the GitHub Actions workflow `release.yml` in `chaseconey/let-me-in` with the `npm publish` action enabled.
