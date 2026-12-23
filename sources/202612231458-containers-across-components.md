---
participants: [technicalpickles]
---

# Containers across components

A review of how Steading's repositories run containers, mostly for tests and development, read from each default branch and almanac's `go-rewrite` branch. The components had each worked these out separately. Nothing was rebuilt or rerun for the review.

## testcontainers on rootless Podman

skift, horizon and mill assume rootless Podman on developer machines. All three point `DOCKER_HOST` at `$XDG_RUNTIME_DIR/podman/podman.sock`, because testcontainers looks only for Docker sockets, and run Ryuk as a privileged container, which it needs to reach a Podman socket. Ryuk is the extra container testcontainers starts to remove a run's containers once the test process disconnects, so a crashed run doesn't leave them behind. mill turns Ryuk off inside a `systemd-nspawn` machine, where a privileged container can't start (`crun: mount sysfs to sys: Operation not permitted`) and the machine's root is discarded with the run. Ryuk waits ten seconds after the test process disconnects, and mill widens that with `RYUK_RECONNECTION_TIMEOUT` to `5m`, because Ryuk otherwise removes a database under a long spec. almanac's Go rewrite turns Ryuk off everywhere. What to do on an ordinary host wasn't settled.

skift can use a running server in place of a container, named by `SKIFT_TEST_POSTGRES_URL`: "one testcontainers session per worker races the others on podman's networks, and a teardown that loses fails the run."

## PostgreSQL in a container

- Podman's journald log driver intermittently drops everything the server writes after the entrypoint hands over, so a wait on the "ready to accept connections" line stalls against a database that is up. skift waits for the port, then polls a query. The temporary server `initdb` runs doesn't listen on TCP.
- The `postgres:18` image declares `/var/lib/postgresql` as a volume. mill mounts tmpfs there, so no anonymous volume is created.
- skift and horizon set `init: true` in Compose. With the postmaster as PID 1, an orphaned `psql` or `pg_isready` that dies of a signal reads as a crashed backend, and every server process restarts.

## Leftovers

Teardowns that ran `podman rm -f` without `-v` left 1,229 anonymous PostgreSQL volumes, 93 GB, and filled a Podman VM (console pull request 109). In mill, 491 volumes, 37 GB, filled a disk (mill pull request 55). Podman doesn't copy a container's labels to its anonymous volumes, so a label filter on volumes matches nothing.

## cgroups

A `podman run` from inside a systemd slice lands under `user@1000.service` and survives the slice's stop, unless it runs with `--cgroups=split`. A container started through the Podman API socket, which is what testcontainers does, escapes the slice either way.

## CI

The CI runners mill and horizon use ship the Podman command but not its API socket, and Docker with one. mill, horizon and skift point testcontainers at Docker in CI (with `DOCKER_HOST=unix:///var/run/docker.sock`), and call Podman directly for everything else.
