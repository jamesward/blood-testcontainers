This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` and `blood-skill` MCP servers (in `.mcp.json` and `.kiro/settings/mcp.json`). Read the relevant ones before working.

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

## Exceptions

What stays here although Blood 0.0.29's `std` or `pkg/*` covers part of it (compared with all of `std.sig` and `pkg.sig`):

- `testcontainers.Engine`, `Call`, `Body` and `Reply` stay instead of `http.Client` and its request and response types: `http.Client` has no Unix-socket layer, and providing one for Docker would also capture the `http.Client` calls of the code under test.
- `testcontainers.ExecResult` stays instead of `std.sys.Output`: Docker reports an `i64` exit code without a signal, where `std.sys.Exit` holds a `u8`, and `timed_out`/`elapsed_ms` don't apply.
- `testcontainers.File` and `tar_of` stay: `pkg/tar` writes entries from a `tar.Header` and bytes, and has no in-memory file list to archive.
- `wait_log` and `wait_port` poll every 200 ms in their own loop instead of `schedule.retry_with`: they stop early when the container exits, which a retry schedule would need closures and the same checks for. `std.test.wait_until` (0.0.29) is the same poll loop, but it's test support in `std.test` and returns only `bool`, so the exit and timeout errors would still need a closure around the same checks.
- `process_alive` and `port_open` stay: `std.sys.Process` and `std.sys.Net` have `kill(pid, 0)` and `connect`, but no liveness or port probe.
- Engine API paths interpolate Docker's own ids directly, not through `std.url"..."`, which adds `std.Malformed` to every call; user-supplied values (image references, build tags, filters) go through `std.url.encode_component`. `std.url.QueryParams` (0.0.29) isn't used for the fixed query strings: its default `.Form` encoding writes `+` for a space, and with `.Percent` it gives the same bytes as `encode_component` for more code.
- `image_ref`, `progress_result`, `demux` and `message_of` are Docker-specific; Blood has no Docker image reference, progress stream or log-frame parser.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.
