---
type: topic
summary: How Steading components run rootless Podman on Linux, and the traps they have met.
---
# Podman

[Steading's](steading.md) components run containers for development and tests with [Podman](https://podman.io/), rootless on developer machines: as your own user, with no system daemon. These are the places it has surprised a component. For tests that start their own containers, see [testcontainers](testcontainers.md).[^containers]

## Cleaning up

Use `podman rm -f -v`. An image can ask for a volume nobody named, and without `-v` it stays behind until the disk is full. Podman doesn't copy the container's labels to it, so you can't find it by label afterwards.[^containers]

## Compose

skift and horizon set `init: true` on PostgreSQL. Without it the server is the first process in the container and inherits orphaned `psql` and `pg_isready` processes. If one dies from a signal, PostgreSQL reads it as one of its own crashing and restarts.[^containers]

## systemd slices

A systemd slice is a group of processes you can stop all at once. `podman run` stays inside it only with `--cgroups=split`. A container started through the API socket, including one from testcontainers, lands outside it either way.[^containers]

## Where the config lives

- [skift's Compose file](https://github.com/steading-ai/skift/blob/main/compose.yaml)
- [horizon's Compose file](https://github.com/steading-ai/horizon/blob/main/compose.yaml)
- [mill's sandbox design](https://github.com/steading-ai/mill/blob/main/docs/sandbox.md)

[^containers]: [Containers across components](../sources/202612231458-containers-across-components.md)
