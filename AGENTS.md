This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` MCP server (in `.mcp.json` and `.kiro/settings/mcp.json`), which serves the `blood` Skill at the version of the `toolchain:` pin. Read the relevant ones before working.

## Layout

- `engine.blood`: `testcontainers.Engine` (one buffered Engine API exchange), `Engine.Live` over the Unix socket via `http.HttpStream.open_fd`, and `testcontainers.Error`.
- `wire.blood`: Docker's JSON bodies as `@derive(std.Json)` types (`rename_all: "PascalCase"`).
- `container.blood`: `Spec`, `start`, `with_container`, waits, logs, exec, cleanup and reaping.
- `image.blood`: pull, `image_exists`, `build` from in-memory files (`pkg/tar`).
- `*_tests.blood`: unit tests, with a scripted `FakeEngine` layer that records calls in `std.sys.MemFs`.
- `live_tests.blood`: tests against the local daemon; each returns early when `testcontainers.should_run()` is `false` (no daemon), and fails instead when `TESTCONTAINERS_REQUIRED=1`, which CI sets.

## Rules

- Every code example in README.md has a matching test in `live_tests.blood`. When adding or changing an example, change the test too.
- New Engine API calls go through `testcontainers.Engine`, so they can be faked. Cover each with a `FakeEngine` unit test and, when it touches Docker behavior, a live test.
- Keep `blood lint` free of findings in this package.
- A live test must leave no containers behind; `live: a container that exits before it's ready fails and is removed` checks the error path.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.
