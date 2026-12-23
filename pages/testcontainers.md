---
type: topic
summary: How Steading components run testcontainers against rootless Podman, and the traps they have met.
---
# testcontainers

[testcontainers](https://golang.testcontainers.org/) is the Go library that lets a test start its own containers, and [Steading's](steading.md) components use it mostly for PostgreSQL. What a test run creates gets its own name and is cleaned up: see the [tech stack](tech-stack.md#tests-run-in-parallel). The rest of this page is what particular components do, and what they've run into.[^containers]

## Finding Podman

testcontainers talks to the container runtime over an API socket and only looks for Docker's. On Linux, skift, horizon and mill point `DOCKER_HOST` at rootless Podman's, `unix://$XDG_RUNTIME_DIR/podman/podman.sock`.[^containers]

## Ryuk

A crashed test run can't remove its own containers, so testcontainers starts one more, called Ryuk, to do it. Ryuk watches the connection from the test process and removes that run's containers shortly after it closes.[^containers]

- skift, horizon and mill run Ryuk as a privileged container (`TESTCONTAINERS_RYUK_CONTAINER_PRIVILEGED=true`), which it needs to reach a Podman socket.[^containers]
- almanac's Go rewrite turns it off everywhere (`TESTCONTAINERS_RYUK_DISABLED=true`).[^containers]
- mill turns it off inside a [`systemd-nspawn`](https://www.freedesktop.org/software/systemd/man/latest/systemd-nspawn.html) sandbox, where a privileged container can't start.[^containers]
- Ryuk waits ten seconds after the connection closes. mill raises `RYUK_RECONNECTION_TIMEOUT` to `5m`, because otherwise it removes a database under a long test.[^containers]

## PostgreSQL

- Podman's log driver sometimes loses the server's output, so waiting on a log line can hang while the database is up. skift waits for the port, then retries a query.[^containers]
- The `postgres:18` image declares `/var/lib/postgresql` as a volume. mill mounts an in-memory filesystem (tmpfs) there, so no volume is left behind.[^containers]
- Starting a container per parallel test process can hit races in Podman's networking. skift can use one running server instead, named by `SKIFT_TEST_POSTGRES_URL`.[^containers]

## CI

The runners mill and horizon use have the `podman` command and no Podman API socket. CI for mill, horizon and skift points testcontainers at Docker with `DOCKER_HOST=unix:///var/run/docker.sock`.[^containers]

## Where the config lives

- [skift's test support](https://github.com/steading-ai/skift/blob/main/internal/testsupport/postgres.go)
- [horizon's test support](https://github.com/steading-ai/horizon/blob/main/internal/testsupport/postgres.go)
- [mill's test support](https://github.com/steading-ai/mill/blob/main/internal/testsupport/postgres.go)
- [almanac's Go rewrite Makefile](https://github.com/steading-ai/almanac/blob/go-rewrite/Makefile)

For the runtime itself, see [Podman](podman.md).

[^containers]: [Containers across components](../sources/202612231458-containers-across-components.md)
