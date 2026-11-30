---
type: project
status: concept
summary: Makes a curated set of engineering decisions executable, distributable, and continuously adoptable across repositories.
---
# Groundskeeper

Groundskeeper, `gk`, makes a curated set of engineering and architectural decisions executable, distributable, and continuously evolvable. It establishes and maintains the foundations software projects are built on, without owning their business logic.[^gk] You author a foundation that reflects your own stack, conventions, quality standards, and taste; Steading's own foundation is its first consumer, not a requirement for using it.[^gk]

## Status

Groundskeeper is an idea under exploration, with a working name. Nothing is built, and the first step is an investigation of what [horizon](horizon.md) and [skift](skift.md) already share.[^gk]

## Why

A template captures a starting point at one moment. Groundskeeper serves new projects and the continued adoption of better practices in existing ones, so an individual or small team can keep a polyrepo architecture without maintenance growing with the number of repositories. New services start from a mature foundation, and services become cheap to prototype, replace, and discard.[^gk] It targets the repeated, accidental costs of maintaining an engineering environment, not the inherent costs of distributed systems.[^gk]

> The cost of adopting an improved engineering practice should approach the cost of discovering and codifying it, rather than scale linearly with the number of services that benefit from it.[^gk]

You establish taste and make the architectural decisions. Deterministic tooling applies them wherever it can, and agents handle the adoption work that needs semantic judgment.[^gk]

## Principles

- **Determinism first.** No agent does work that generation, reconciliation, shared implementation, or a deterministic transformation can do reliably.[^gk]
- **Continuous evolution.** A foundation is a versioned, living distribution of practices, not a one-shot scaffold.[^gk]
- **Explicit ownership.** The foundation's responsibilities are separate from the service's, and business logic and intentional variation stay with the service.[^gk]
- **Executable taste.** Verifiable contracts are preferred to conventions written only in prose; documentation supplies the rationale rules can't.[^gk]
- **Composition over reinvention.** Version selection, dependency updates, CI, and agent delegation come from existing tools. Groundskeeper isn't a package manager, task runner, or agent orchestrator.[^gk]
- **Empirical abstraction.** Commonality is discovered in working services before it is extracted; sharing a stack is no reason for a monolithic framework.[^gk]
- **Economical context.** Consistent repositories leave an agent less to discover.[^gk]

## How a foundation is shared

A foundation is a versioned development dependency of each repository, installed and selected with mise, and its binary is built from a template: a directory tree embedded with `go:embed` and rendered with `text/template`, so it stays inspectable.[^gk] Scaffolding a new project and reconciling an existing one are separate operations.[^gk]

Each kind of practice gets the mechanism that fits it: shared runtime libraries, scaffolding, generators, managed assets, reusable workflows, conformance rules, shared test infrastructure, deterministic migrations, and, last, agent-assisted adoption.[^gk] The proposed ownership model marks each file managed, generated, scaffolded, constrained, or unmanaged, and an update never silently overwrites service-owned work.[^gk]

Updates arrive the way any dependency's do. Renovate proposes a new foundation version, deterministic reconciliation and generation handle what needs no judgment, and CI fails on the remaining deviations with actionable diagnostics. [almanac](almanac.md) can turn those failures into adoption work for an agent, but Groundskeeper doesn't depend on it: ordinary CI and a person fixing failures are enough.[^gk] Intentional variation is an explicit, scoped, justified, reviewable exception, never a way to satisfy CI by disabling a rule.[^gk]

## Where it fits

[Workshop](workshop.md) holds the reusable implementations, such as libraries, generators, and analyzers. The Steading foundation selects and configures them and encodes Steading's judgment about their use. Groundskeeper is the generic machinery that makes such a foundation executable and continuously adoptable, and it stays useful to anyone who never adopts Workshop.[^workshop]

## Name

A groundskeeper establishes and maintains the grounds on which independent activities happen, without deciding what goes on inside the buildings, and keeps caring for them season after season. Farmhand, Tiller, Rototiller, Trellis, Steward, and Loam were the other candidates.[^gk]

[^gk]: [Groundskeeper: evolving engineering foundations](../sources/202611300157-groundskeeper-engineering-foundations.md)
[^workshop]: [Workshop and repository boundaries](../sources/202611300216-workshop-repository-boundaries.md)
