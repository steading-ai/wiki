---
type: project
status: concept
summary: The proposed monorepo for the engineering capabilities Steading shares, such as libraries, generators, analyzers, test utilities, and UI components.
---
# Workshop

Workshop, `steading-ai/workshop`, is the proposed home for the engineering capabilities Steading's products share: a monorepo within a polyrepo ecosystem. It is a place to develop, refine, test, and consume what makes the products easier to build and maintain.[^workshop]

## Status

Workshop is a direction, not a repository. Its contents, and the order in which existing implementations move into it, wait on an investigation of what [horizon](horizon.md) and [skift](skift.md) share.[^workshop]

## Remit

Workshop's remit is illustrative, not a migration checklist or a layout:[^workshop]

- Service runtime libraries: lifecycle, systemd readiness, health checks, configuration, logging, and observability.
- Generators for MCP interfaces, CLI commands, Claude Code plugins, documentation, and other derived artifacts.
- Lint analyzers, architecture checks, token-efficiency measurement, and other quality tooling.
- Test infrastructure, fixtures, protocol conformance tests, and evaluation utilities.
- Build, packaging, and release tooling, where a reusable implementation is warranted.
- A UI kit of components and design primitives, once common patterns emerge from the products.
- Experimental capabilities that don't yet warrant their own identity or repository.

Workshop is not a mandatory application framework. You can use one generator or library without taking an unrelated runtime dependency, UI stack, or all of Steading's conventions, and interfaces stay explicit and composable while implementations live together.[^workshop]

## Where it fits

| Component | Responsibility |
|-----------|----------------|
| Workshop | Reusable engineering implementations |
| [Groundskeeper](groundskeeper.md) | Generic machinery for authoring, distributing, reconciling, and checking versioned engineering foundations |
| Steading foundation | Steading's curated composition of templates, tools, decisions, conventions, conformance rules, and adoption guidance |
| Product repositories | Product behavior, domain models, interfaces, and intentional variation from the foundation |

For example, Workshop implements an MCP generator and a token-efficiency analyzer, the foundation configures the generator and sets the discovery-token budget, Groundskeeper distributes and runs both, and a product supplies its API definitions and documentation.[^workshop] How the foundation is packaged, and whether it gets a `foundation` repository of its own, is undecided.[^workshop] Workshop's capabilities are useful without Groundskeeper, and Groundskeeper without Workshop.[^workshop]

## Growing and extracting

A capability starts as a small, useful package and grows through real use. Being consumable alone doesn't require its own repository or versioned module: module, artifact, and release boundaries arrive when they're worth their overhead, and a Go library, a generator, and a UI package needn't share a versioning scheme.[^workshop]

A capability moves to its own repository when it develops an independent identity or lifecycle: independent users, its own contributors, different compatibility commitments or release cadence, or an ownership boundary the monorepo makes hard to respect. Size alone isn't a reason. Nor is a library extracted from a product before commonality is demonstrated; some duplication is useful while alternatives are explored.[^workshop]

## Name

Workshop names a place where capabilities are made and refined, not merely stored. Toolshed was considered, and may suit a future capability for managing agent tools.[^workshop]

[^workshop]: [Workshop and repository boundaries](../sources/202611300216-workshop-repository-boundaries.md)
