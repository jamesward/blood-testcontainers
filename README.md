# blood-testcontainers

[![test](https://github.com/jamesward/blood-testcontainers/actions/workflows/test.yml/badge.svg)](https://github.com/jamesward/blood-testcontainers/actions/workflows/test.yml)

Docker containers for [Blood](https://github.com/anomalyco/blood) tests. A test starts a
container, waits until it's ready, uses it, and the library removes it afterwards. It all runs
inside `blood test`.

> Blood is pre-alpha, and so is this library.

The library talks to the Docker Engine API over the daemon's Unix socket. It doesn't need the
`docker` CLI.

## Add it

Add the package as a test dependency, with the capabilities it uses. Blood gives a package
nothing it isn't granted, so the root manifest (your `package.blood`, or `workspace.blood` in a
workspace) also grants what its `http` dependency needs:

```blood
Package {
    name: "app"
    test_deps: [
        Dep {
            name: "testcontainers",
            source: .Git { url: "https://github.com/jamesward/blood-testcontainers", branch: "main" },
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler],
        }
    ]
    grants: [
        Grant { via: ["testcontainers", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Grant { via: ["testcontainers", "http", "schedule"], caps: [.Clock] }
        Grant { via: ["testcontainers", "http", "tls"], caps: [.Fs] }
        Grant { via: ["testcontainers", "http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Then run `blood pkg lock`. Tests reach the daemon through `std.sys.Host`, so each one
provides `std.sys.Host` and `testcontainers.Engine.Live`.

The library needs Blood (the version `package.blood` pins) and a Docker Engine (or a Podman socket) on the same machine.

## Run a container

```blood
test "a container's output and exit code" {
    provide { std.sys.Host, testcontainers.Engine.Live } {
        if !testcontainers.should_run()? { return }
        let spec = testcontainers.Spec { image: "alpine:3.20", cmd: ["sh", "-c", "echo out; echo err >&2; exit 3"] }
        let (code, logs) = testcontainers.with_container(spec) { c => (c.wait(60_000)?, c.logs()?) }?
        assert code == 3
        assert logs == testcontainers.Logs { stdout: "out\n", stderr: "err\n" }
    }
}
```

`with_container` removes the container when the body returns or fails. To manage the container
yourself, call `testcontainers.start(spec)` and later `testcontainers.remove(move c)`.

`testcontainers.should_run()` is `false` when no daemon answers, so returning early on it keeps
`blood test` green on machines without Docker. `blood test` counts a test that returns early as
passed, though, so where the Docker tests must run, such as in CI, set `TESTCONTAINERS_REQUIRED=1`:
`should_run()` then fails with `Unavailable` instead. `testcontainers.available()` only answers
whether a daemon is there.

## Spec

| Field | Default | Meaning |
|---|---|---|
| `image` | required | The image. A name without a tag gets `:latest`. |
| `cmd` | `[]` | Replaces the image's `CMD`. |
| `env` | `[]` | `NAME=value` entries. |
| `ports` | `[]` | Container TCP ports to publish on `127.0.0.1` at random host ports. |
| `network` | `.Bridge` | `.Host` joins the host's network namespace (Linux). |
| `wait` | `.Started` | When `start` returns; see below. |
| `pull` | `.IfMissing` | `.Always` or `.Never` (for images you built). |

## Wait until it's ready

- `.Started`: as soon as Docker has started it.
- `.Log { text, timeout_ms }`: when `text` appears in stdout or stderr.
- `.Port { port, timeout_ms }`: when the port accepts a TCP connection from the host.

Each wait fails `Error.Exited { code }` if the container stops first, or `Error.Timeout` if it
runs out of time. Both default to 60 seconds. Docker's bridge proxy can accept a connection on a
published port before the program inside listens. When the program prints a ready line, prefer
`.Log`.

```blood
test "a published port" {
    provide { std.sys.Host, testcontainers.Engine.Live } {
        if !testcontainers.should_run()? { return }
        let script = "echo ready; exec nc -lk -p 8080 -e printf hello"
        let spec = testcontainers.Spec { image: "alpine:3.20", cmd: ["sh", "-c", script], ports: [8080], wait: .Log { text: "ready" } }
        let got = testcontainers.with_container(spec) { c => read_port(c.host_port(8080)?)? }?
        assert got == "hello"
    }
}
```

## Use a running container

| Call | Result |
|---|---|
| `c.host_port(port)` | The host port for a published container port. On `.Host`, the port itself. |
| `c.host()` | `"127.0.0.1"` |
| `c.logs()` | `Logs { stdout, stderr }` so far |
| `c.wait(timeout_ms)` | Waits for the container to stop and returns its exit code (`0` waits forever). |
| `c.exec(cmd)` | `ExecResult { code, stdout, stderr }` |
| `c.stop(timeout_s)` | Stops it. Docker kills it after `timeout_s` seconds. |

## Build an image

`build` takes the build context as files in memory, one of them a `Dockerfile`. It returns the
image id.

```blood
let id = testcontainers.build("my-test-image:latest", [
    testcontainers.File { path: "Dockerfile", text: "FROM alpine:3.20\nCOPY greeting.txt /greeting.txt\nCMD [\"cat\", \"/greeting.txt\"]\n" },
    testcontainers.File { path: "greeting.txt", text: "built\n" },
])?
let spec = testcontainers.Spec { image: "my-test-image:latest", pull: .Never }
```

A failed build fails `Error.Protocol`. Its `detail` holds the failing step's message and the build
output before it.

## Cleanup

Every container carries the labels `org.testcontainers=true` and
`org.testcontainers.blood.pid=<pid of the test process>`. Before each `start`, the library
removes labelled containers whose process no longer runs. This covers containers left behind by a
test that trapped (Blood skips `defer` on a trap) or by a killed run. Containers from test
processes that are still running are left alone.

## The daemon

`testcontainers.Engine.Live` connects to `DOCKER_HOST` when it's a `unix://` URL, and to
`/var/run/docker.sock` otherwise. Other `DOCKER_HOST` schemes (`tcp://`, `ssh://`) fail
`Error.Unavailable`. Rootless Docker and Podman work when `DOCKER_HOST` points at their socket.

`testcontainers.Engine` is a service with one operation, `call(Call) -> Reply`. A test can
provide its own layer in place of `Engine.Live` to script the daemon's answers;
`container_tests.blood` does this.

## Errors

`testcontainers.Error`:

- `Unavailable { detail }`: the daemon can't be reached.
- `Api { status, message }`: Docker answered with an error.
- `Protocol { detail }`: an answer didn't parse, or a pull or build failed.
- `Timeout { what }`: a wait or a request ran out of time.
- `Exited { code }`: the container stopped before it was ready.
- `NoPort { port }`: the container doesn't publish that port.

## Develop

```sh
blood pkg fetch       # once, after cloning
blood test            # unit tests, plus live tests when Docker answers
blood check && blood lint
```

The live tests (`live_tests.blood`) pull `alpine:3.20`, and build two images tagged
`blood-testcontainers-test` and `blood-testcontainers-broken`. CI
(`.github/workflows/test.yml`) installs the Blood that `package.blood` pins and runs all
of them against the runner's Docker daemon.

## License

MIT. See [LICENSE](LICENSE).
